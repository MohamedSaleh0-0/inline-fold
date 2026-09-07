## reflectionCategories.json

```json
[
  {
    "id": "tadabbur",
    "name": "تدبر",
    "folder": "تدبرات",
    "isBuiltin": true
  },
  {
    "id": "athar",
    "name": "أثر",
    "folder": "آثار",
    "isBuiltin": true
  }
]

```

## application\use-cases\LinkReflectionToVerses.ts

```typescript
import type { Ayah } from "../../domain/entities/Ayah";
import type { ReflectionCategory } from "../../domain/entities/ReflectionCategory";
import type { EditorPort, EditorPosition } from "../../domain/ports/EditorPort";
import type { QuranRepository } from "../../domain/ports/QuranRepository";
import type { ReflectionFileRepository } from "../../domain/ports/ReflectionFileRepository";
import type { CompiledVerseReference } from "../../domain/value-objects/VerseReference";
import type { ArabicNormalizer } from "../../domain/services/ArabicNormalizer";
import type { ReflectionFileNameBuilder } from "../../domain/services/ReflectionFileNameBuilder";
import type { FormattingOptions, VerseOutputFormatter } from "../../domain/services/VerseOutputFormatter";
import type { HeadingLevel, Locale } from "../../config/types";
import { t } from "../../config/strings";

export interface ReflectionLinkOptions {
	locale: Locale;
	/** True (default) = a real "move": the original selection is removed
	 *  from the editor once it's been written to every target ayah file.
	 *  False leaves it in place — a copy instead of a move. */
	deleteSelectionAfterLinking: boolean;
	entryHeadingLevel: HeadingLevel;
	/** Used only when quoting the full passage for a range link. */
	quoteFormattingOptions: FormattingOptions;
}

export interface DetectedCitation {
	surahId: number;
	surahName: string;
	startAyah: number;
	endAyah: number;
}

function formatDateISO(date: Date): string {
	const y = date.getFullYear();
	const m = String(date.getMonth() + 1).padStart(2, "0");
	const d = String(date.getDate()).padStart(2, "0");
	return `${y}-${m}-${d}`;
}

/**
 * Links a selected piece of writing (a تدبر, أثر, or any other configured
 * category — see ReflectionCategoryCatalog) to an ayah or ayah range —
 * one dedicated file **per ayah**, not per range: linking a تدبر about
 * 3-5 writes the identical entry into ayah 3's file, ayah 4's file, and
 * ayah 5's file, each noting it's range-wide (not specific to that one
 * ayah) and quoting the full passage — so searching/browsing by any one
 * ayah in the range finds it directly, since it lives in that ayah's own
 * file. A single-ayah link skips both the range notice and the quoted
 * passage, since the file's own title already says which ayah it's about
 * (per explicit request: quoting is for passages, not single ayat).
 */
export class LinkReflectionToVerses {
	constructor(
		private readonly repository: QuranRepository,
		private readonly normalizer: ArabicNormalizer,
		private readonly reference: CompiledVerseReference,
		private readonly formatter: VerseOutputFormatter,
		private readonly fileNameBuilder: ReflectionFileNameBuilder,
		private readonly files: ReflectionFileRepository
	) {}

	/** If `text` already contains one of the user's own wrapped ayah
	 *  citations (the same `[Surah:N-M]` format used elsewhere in the
	 *  plugin), resolves the ayah range directly from it so the caller
	 *  can skip the manual verse picker entirely. */
	detectExistingCitation(text: string): DetectedCitation | null {
		const match = this.reference.find(text);
		if (!match) return null;
		const surah = this.repository.findSurahByName(this.normalizer.normalizeForSearch(match.surahName));
		if (!surah) return null;
		return { surahId: surah.id, surahName: surah.name, startAyah: match.startAyah, endAyah: match.endAyah };
	}

	async execute(
		editor: EditorPort,
		selectionStart: EditorPosition,
		selectionEnd: EditorPosition,
		reflectionText: string,
		category: ReflectionCategory,
		surahId: number,
		surahName: string,
		startAyah: number,
		endAyah: number,
		options: ReflectionLinkOptions
	): Promise<void> {
		const isRange = endAyah > startAyah;
		const quotedPassage = isRange ? this.buildQuotedPassage(surahId, startAyah, endAyah, options.quoteFormattingOptions) : null;
		const entryMarkdown = this.buildEntryMarkdown(
			reflectionText,
			category.name,
			isRange,
			startAyah,
			endAyah,
			quotedPassage,
			options.entryHeadingLevel,
			options.locale
		);

		for (let ayahId = startAyah; ayahId <= endAyah; ayahId++) {
			const ayah = this.repository.findAyah(surahId, ayahId);
			const fileTitle = ayah
				? this.fileNameBuilder.build(surahName, ayahId, ayah.text)
				: this.fileNameBuilder.build(surahName, ayahId, "");
			await this.files.appendEntry(category, { surahId, surahName, ayahId, fileTitle, entryMarkdown });
		}

		if (options.deleteSelectionAfterLinking) {
			editor.replaceRange("", selectionStart, selectionEnd);
		}
	}

	private buildQuotedPassage(surahId: number, startAyah: number, endAyah: number, formatting: FormattingOptions): string | null {
		const ayahs: Ayah[] = [];
		for (let ayahId = startAyah; ayahId <= endAyah; ayahId++) {
			const found = this.repository.findAyah(surahId, ayahId);
			if (found) ayahs.push(found);
		}
		return ayahs.length > 0 ? this.formatter.format(ayahs, formatting) : null;
	}

	private buildEntryMarkdown(
		reflectionText: string,
		categoryName: string,
		isRange: boolean,
		startAyah: number,
		endAyah: number,
		quotedPassage: string | null,
		headingLevel: HeadingLevel,
		locale: Locale
	): string {
		const lines: string[] = [`${headingLevel} ${formatDateISO(new Date())}`, ""];

		if (isRange) {
			lines.push(
				`> [!note] ${t(locale, "reflection.rangeNoticeTitle")}`,
				`> ${t(locale, "reflection.rangeNoticeBody", { category: categoryName, start: startAyah, end: endAyah })}`,
				""
			);
			if (quotedPassage) lines.push(quotedPassage, "");
		}

		lines.push(reflectionText.trim());
		return lines.join("\n");
	}
}

```

## commands\commandManager.ts

```typescript
import { Editor, Notice, Plugin } from "obsidian";
import { FoldParser } from "../core/parser";
import { assignFoldKeys, flattenFoldTree } from "../core/foldTree";
import { FoldClass, FoldNode } from "../core/types";
import { PluginDataStore } from "../data/PluginDataStore";

const WORD_CHAR = /[\p{L}\p{N}_-]/u;

export class CommandManager {
  private registeredIds: string[] = [];

  constructor(
    private plugin: Plugin,
    private dataStore: PluginDataStore,
  ) {}

  refresh(): void {
    this.removeAll();
    const settings = this.dataStore.getSettings();

    for (const cls of settings.classes) {
      const toggleId = `toggle-encapsulation-${cls.id}`;
      this.plugin.addCommand({
        id: toggleId,
        name: `Toggle encapsulation: ${cls.name}`,
        editorCallback: (editor: Editor) => this.toggleEncapsulation(editor, cls),
      });
      this.registeredIds.push(toggleId);

      const expandId = `expand-all-${cls.id}`;
      this.plugin.addCommand({
        id: expandId,
        name: `Expand all: ${cls.name}`,
        editorCallback: (editor: Editor) => this.setAllFoldsInFile(editor, true, cls.id),
      });
      this.registeredIds.push(expandId);

      const collapseId = `collapse-all-${cls.id}`;
      this.plugin.addCommand({
        id: collapseId,
        name: `Collapse all: ${cls.name}`,
        editorCallback: (editor: Editor) => this.setAllFoldsInFile(editor, false, cls.id),
      });
      this.registeredIds.push(collapseId);
    }

    const globalId = "toggle-fold-at-cursor";
    this.plugin.addCommand({
      id: globalId,
      name: "Toggle expansion/collapse of folded text",
      editorCallback: (editor: Editor) => this.toggleFoldAtCursor(editor),
    });
    this.registeredIds.push(globalId);

    const expandAllId = "expand-all-folds";
    this.plugin.addCommand({
      id: expandAllId,
      name: "Expand all folds in note",
      editorCallback: (editor: Editor) => this.setAllFoldsInFile(editor, true),
    });
    this.registeredIds.push(expandAllId);

    const collapseAllId = "collapse-all-folds";
    this.plugin.addCommand({
      id: collapseAllId,
      name: "Collapse all folds in note",
      editorCallback: (editor: Editor) => this.setAllFoldsInFile(editor, false),
    });
    this.registeredIds.push(collapseAllId);

    const nextId = "jump-to-next-fold";
    this.plugin.addCommand({
      id: nextId,
      name: "Jump to next fold",
      editorCallback: (editor: Editor) => this.jumpToFold(editor, 1),
    });
    this.registeredIds.push(nextId);

    const prevId = "jump-to-previous-fold";
    this.plugin.addCommand({
      id: prevId,
      name: "Jump to previous fold",
      editorCallback: (editor: Editor) => this.jumpToFold(editor, -1),
    });
    this.registeredIds.push(prevId);

    const focusId = "collapse-all-and-jump-to-first-fold";
    this.plugin.addCommand({
      id: focusId,
      name: "Start focus mode (collapse all, jump to first fold)",
      editorCallback: (editor: Editor) => {
        this.setAllFoldsInFile(editor, false);
        this.jumpToFold(editor, 1, { fromStart: true });
      },
    });
    this.registeredIds.push(focusId);
  }

  private removeAll(): void {
    const commands = (this.plugin.app as unknown as { commands?: { removeCommand?: (id: string) => void } })
      .commands;
    for (const id of this.registeredIds) {
      commands?.removeCommand?.(`${this.plugin.manifest.id}:${id}`);
    }
    this.registeredIds = [];
  }

  /** Wraps/unwraps text in a class's delimiters — an editing operation, distinct from expand/collapse. */
  private toggleEncapsulation(editor: Editor, cls: FoldClass): void {
    const parser = new FoldParser([cls]);
    const cursor = editor.getCursor();
    const line = editor.getLine(cursor.line);
    const lineOffset = editor.posToOffset({ line: cursor.line, ch: 0 });
    const cursorAbs = lineOffset + cursor.ch;

    const hit = flattenFoldTree(parser.parseLine(line, lineOffset)).find(
      (node) => cursorAbs >= node.from && cursorAbs <= node.to,
    );
    if (hit) {
      const fromCh = hit.from - lineOffset;
      const toCh = hit.to - lineOffset;
      editor.replaceRange(hit.content, { line: cursor.line, ch: fromCh }, { line: cursor.line, ch: toCh });
      editor.setCursor({ line: cursor.line, ch: fromCh });
      return;
    }

    if (cls.useRegex) {
      new Notice(
        `"${cls.name}" uses regex delimiters, so there's no fixed text to insert — type something matching the pattern directly instead.`,
      );
      return;
    }

    if (editor.somethingSelected()) {
      const selection = editor.getSelection();
      if (selection.startsWith(cls.startSymbol) && selection.endsWith(cls.endSymbol)) {
        editor.replaceSelection(selection.substring(cls.startSymbol.length, selection.length - cls.endSymbol.length));
      } else {
        editor.replaceSelection(`${cls.startSymbol}${selection}${cls.endSymbol}`);
      }
      return;
    }

    let start = cursor.ch;
    let end = cursor.ch;
    while (start > 0 && WORD_CHAR.test(line[start - 1])) start--;
    while (end < line.length && WORD_CHAR.test(line[end])) end++;

    if (start < end) {
      const word = line.substring(start, end);
      editor.replaceRange(
        `${cls.startSymbol}${word}${cls.endSymbol}`,
        { line: cursor.line, ch: start },
        { line: cursor.line, ch: end },
      );
      editor.setCursor({ line: cursor.line, ch: start + cls.startSymbol.length + word.length + cls.endSymbol.length });
    } else {
      editor.replaceRange(`${cls.startSymbol}${cls.endSymbol}`, cursor);
      editor.setCursor({ line: cursor.line, ch: cursor.ch + cls.startSymbol.length });
    }
  }

  /** Flips persisted expand/collapse state — never touches document text. */
  private toggleFoldAtCursor(editor: Editor): void {
    const settings = this.dataStore.getSettings();
    const filePath = this.plugin.app.workspace.getActiveFile()?.path;
    if (!filePath) return;

    const { allRoots, cursorAbs, cursorLineStart, cursorLineEnd } = this.parseWholeDocument(editor);
    if (allRoots.length === 0) return;

    const keys = assignFoldKeys(allRoots);
    const lineNodes = allRoots.filter((n) => n.from >= cursorLineStart && n.from <= cursorLineEnd);
    if (lineNodes.length === 0) return;

    const flip = (node: FoldNode): void => {
      const key = keys.get(node) as string;
      this.dataStore.setExpanded(filePath, key, !this.dataStore.isExpanded(filePath, key));
    };

    if (settings.hotkeyExpansionTarget === "line") {
      lineNodes.forEach(flip);
      return;
    }

    let closest = lineNodes[0];
    let bestDist = Math.abs(cursorAbs - (closest.from + closest.to) / 2);
    for (const node of lineNodes) {
      const dist = Math.abs(cursorAbs - (node.from + node.to) / 2);
      if (dist < bestDist) {
        bestDist = dist;
        closest = node;
      }
    }
    flip(closest);
  }

  /**
   * Moves the cursor to the next (or previous, direction -1) fold's
   * start in document order, wrapping around at either end so stepping
   * through a note for review is cyclic. With `fromStart`, always jumps
   * to the very first fold rather than "the next one after the cursor"
   * — used by focus mode's initial jump.
   */
  private jumpToFold(editor: Editor, direction: 1 | -1, opts: { fromStart?: boolean } = {}): void {
    const { allRoots, cursorAbs } = this.parseWholeDocument(editor);
    if (allRoots.length === 0) {
      new Notice("No folds in this note.");
      return;
    }

    const sorted = [...allRoots].sort((a, b) => a.from - b.from);
    let target: FoldNode;
    if (opts.fromStart) {
      target = sorted[0];
    } else if (direction === 1) {
      target = sorted.find((n) => n.from > cursorAbs) ?? sorted[0];
    } else {
      target = [...sorted].reverse().find((n) => n.from < cursorAbs) ?? sorted[sorted.length - 1];
    }

    const pos = editor.offsetToPos(target.from);
    editor.setCursor(pos);
    editor.scrollIntoView({ from: pos, to: editor.offsetToPos(target.to) }, true);
  }

  /** Sets every fold in the note (or every fold of one class, if classId
   * is given) to expanded/collapsed. Includes nested folds, not just
   * top-level ones — flattenFoldTree covers the whole tree.
   *
   * Positions here are per-line (offset 0 for each line) rather than
   * absolute — fine, since assignFoldKeys never looks at position, only
   * traversal order, and processing lines top-to-bottom in order
   * produces identical keys to the absolute-offset version used
   * elsewhere.
   */
  private setAllFoldsInFile(editor: Editor, expanded: boolean, classId?: string): void {
    const filePath = this.plugin.app.workspace.getActiveFile()?.path;
    if (!filePath) return;

    const settings = this.dataStore.getSettings();
    const parser = new FoldParser(settings.classes);

    const allRoots: FoldNode[] = [];
    for (let i = 0; i < editor.lineCount(); i++) {
      allRoots.push(...parser.parseLine(editor.getLine(i), 0));
    }

    const keys = assignFoldKeys(allRoots);
    const targetKeys: string[] = [];
    for (const node of flattenFoldTree(allRoots)) {
      if (classId && node.classId !== classId) continue;
      targetKeys.push(keys.get(node) as string);
    }
    this.dataStore.setManyExpanded(filePath, targetKeys, expanded);
  }

  /**
   * Parses the whole document with real absolute offsets (via Editor's
   * own posToOffset, so no hand-rolled line-length accumulation) —
   * needed wherever a command has to reason about cursor position
   * against fold positions, or produce keys consistent with what Live
   * Preview/Reading view compute from the same document.
   */
  private parseWholeDocument(editor: Editor): {
    allRoots: FoldNode[];
    cursorAbs: number;
    cursorLineStart: number;
    cursorLineEnd: number;
  } {
    const settings = this.dataStore.getSettings();
    const parser = new FoldParser(settings.classes);
    const cursor = editor.getCursor();
    const cursorAbs = editor.posToOffset(cursor);
    const cursorLineStart = editor.posToOffset({ line: cursor.line, ch: 0 });
    const cursorLineEnd = cursorLineStart + editor.getLine(cursor.line).length;

    const allRoots: FoldNode[] = [];
    for (let i = 0; i < editor.lineCount(); i++) {
      allRoots.push(...parser.parseLine(editor.getLine(i), editor.posToOffset({ line: i, ch: 0 })));
    }

    return { allRoots, cursorAbs, cursorLineStart, cursorLineEnd };
  }
}

```

## config\defaults.ts

```typescript
import type { NormalizationRule, PluginConfig } from "./types";
import builtinNormalizationRules from "../../data/normalizationRules.json";

/** Seed value for settings.normalizationRules — a snapshot of
 *  data/normalizationRules.json with `enabled: true` added. After first
 *  load this array lives entirely in the user's data.json; edits here
 *  only affect brand-new installs. */
function seedNormalizationRules(): NormalizationRule[] {
	return (builtinNormalizationRules as Array<Record<string, unknown>>).map((r) => ({
		id: String(r.id),
		description: String(r.description),
		pattern: String(r.pattern),
		flags: String(r.flags ?? "g"),
		replacement: String(r.replacement),
		enabled: true,
	}));
}

export const DEFAULT_SETTINGS: PluginConfig = {
	// Text normalization & verse formatting
	stripTashkeel: false,
	useOrnateNumbers: true,
	ornateRingGlyph: "\u06DD", // ۝
	wrapperStart: "\uFD3F", // ﴿
	wrapperEnd: "\uFD3E", // ﴾
	referenceFormat: "[{surah}:{verse}]",
	normalizationRules: seedNormalizationRules(),

	// Qur'anic text styling
	quranFontFamily: "'Amiri', 'KFGQPC Uthman Taha Naskh', serif",
	quranFontSize: 1.1,
	quranLineHeight: 2.1,
	quranColor: "#dfc56b",
	styleOrnateNumbers: true,
	customCss: "",

	// Search & interface
	showAnalytics: true,
	maxSuggestionResults: 30,
	maxSlidingWindowWords: 12,
	interfaceLanguage: "ar",
	searchStrategy: "literal",

	// Tafsir
	defaultTafsirBookId: "saadi",
	favoriteBooksIds: ["saadi", "ibn-katheer", "muyassar"],
	customTafsirBooks: [],
	tafsirBookResolutionOrder: ["explicit", "lineAliases", "favorites", "default"],
	includeAyahTextInTafsir: true,
	useHorizontalDivider: true,
	rangeHeadingLevel: "###",
	bookHeadingLevel: "####",
	tafsirFetchDelayMs: 150,
	tafsirFetchDelayThreshold: 2,

	// Reflections (تدبر / أثر)
	customReflectionCategories: [],
	deleteSelectionAfterLinkingReflection: true,
	reflectionEntryHeadingLevel: "###",
	reflectionFileNameTemplate: "{ayahText} ({surah} {verse})",
	reflectionFileNameAyahTextMaxLength: 60,
};

/** v1 stored the literal string "[Surah:Verse]" as a display-only setting
 *  that nothing ever read (see docs/REQUIREMENTS.md NFR-3). If we see that
 *  exact legacy value on load, upgrade it to the real template so v1 users
 *  don't silently get a non-functional reference format. */
export function migrateLegacySettings(raw: Partial<PluginConfig> | undefined): Partial<PluginConfig> {
	if (!raw) return {};
	if ((raw as { referenceFormat?: string }).referenceFormat === "[Surah:Verse]") {
		return { ...raw, referenceFormat: "[{surah}:{verse}]" };
	}
	return raw;
}


```

## config\strings.ts

```typescript
import type { Locale } from "./types";

/**
 * Transient UI strings (modal placeholders, dashboard labels, notices).
 * Setting names/descriptions live next to their field in
 * presentation/settings/SettingsSchema.ts instead, since those are
 * inherently 1:1 with a field and duplicating a key here would just be
 * indirection without benefit.
 *
 * v1 had these hardcoded inline as Arabic string literals inside DOM
 * builders. This table is the seam NFR-nothing-specific but §5.3/§7 in the
 * docs rely on: adding a locale is "add a key to this object", not "hunt
 * every component for a literal".
 */
export const STRINGS: Record<Locale, Record<string, string>> = {
	ar: {
		"search.placeholder": "اكتب كلمات البحث بدقة لدراسة المواضيع القرآنيّة...",
		"analytics.total": "إجمالي المواضع",
		"analytics.mostQuoted": "الأكثر تكراراً",
		"analytics.densest": "الأعلى كثافة نصية",
		"analytics.empty": "-",
		"rangeEnd.placeholderPrefix": "اختر آية نهاية النطاق لسورة",
		"rangeEnd.placeholderSuffix": "تبدأ من الآية",
		"tafsir.pickerTitle": "تخصيص كُتُب التفسير المطلوبة",
		"tafsir.pickerPlaceholder": "ابحث في كتب التفسير (اكتب اسم المفسر أو جزءاً منه)...",
		"tafsir.pickerEmpty": "لم يتم العثور على كتب تطابق بحثك الحالي.",
		"tafsir.noBookFound": "لم يتم العثور على تفسير لهذا الموضع.",
		"tafsir.fetchFailed": "فشل الاتصال بالشبكة. تم الاحتفاظ بالأمر الحالي دون تغيير.",
		"tafsir.rangeHeading": "تفسير سورة {surah} ({start} - {end})",
		"tafsir.ayahHeadingLabel": "[تفسير آية {ayah}]:",
		"tafsir.emptyBook": "لم يتم العثور على التفسير لهذا الموضوع.",
		"tafsir.pickerConfirm": "إدراج المحدد",
		"tafsir.pickerHint": "اختر كتاباً أو أكثر ثم اضغط «إدراج المحدد» (أو Shift+Enter).",
		"tafsir.addSourceTitle": "+ إضافة مصدر تفسير مخصص",
		"tafsir.addSourceNamePlaceholder": "الاسم",
		"tafsir.addSourceAliasesPlaceholder": "أسماء بديلة، مفصولة بفواصل",
		"tafsir.addSourceUrlPlaceholder": "رابط يحوي {bookId} و{surahId} و{ayahId}",
		"tafsir.addSourceButton": "إضافة",
		"reflection.noSelection": "حدد نصًا أولاً لتسجيله.",
		"reflection.unknownCategory": "تصنيف غير معروف.",
		"reflection.rangeNoticeTitle": "ملحوظة",
		"reflection.rangeNoticeBody": "هذا {category} عام على الآيات من {start} إلى {end}، وليس خاصًا بهذه الآية وحدها.",
	},
	en: {
		"search.placeholder": "Type search words to look up Qur'anic verses...",
		"analytics.total": "Total matches",
		"analytics.mostQuoted": "Most quoted",
		"analytics.densest": "Highest density",
		"analytics.empty": "-",
		"rangeEnd.placeholderPrefix": "Choose the range's ending ayah for",
		"rangeEnd.placeholderSuffix": "starting from ayah",
		"tafsir.pickerTitle": "Choose tafsir books",
		"tafsir.pickerPlaceholder": "Search across all tafsir books (author or part of the name)...",
		"tafsir.pickerEmpty": "No books match your current search.",
		"tafsir.noBookFound": "No tafsir found for this position.",
		"tafsir.fetchFailed": "Network request failed. The line was left unchanged.",
		"tafsir.rangeHeading": "Tafsir of Surah {surah} ({start}-{end})",
		"tafsir.ayahHeadingLabel": "[Tafsir of ayah {ayah}]:",
		"tafsir.emptyBook": "No commentary found for this ayah.",
		"tafsir.pickerConfirm": "Insert selected",
		"tafsir.pickerHint": "Select one or more books, then click \"Insert selected\" (or Shift+Enter).",
		"tafsir.addSourceTitle": "+ Add a custom tafsir source",
		"tafsir.addSourceNamePlaceholder": "Name",
		"tafsir.addSourceAliasesPlaceholder": "aliases, comma-separated",
		"tafsir.addSourceUrlPlaceholder": "URL containing {bookId}, {surahId}, {ayahId}",
		"tafsir.addSourceButton": "Add",
		"reflection.noSelection": "Select some text first to log it.",
		"reflection.unknownCategory": "Unknown reflection category.",
		"reflection.rangeNoticeTitle": "Note",
		"reflection.rangeNoticeBody": "This {category} concerns the range {start}\u2013{end} as a whole, not only this ayah.",
	},
};

export function t(locale: Locale, key: string, vars?: Record<string, string | number>): string {
	const table = STRINGS[locale] ?? STRINGS.ar;
	let value = table[key] ?? STRINGS.ar[key] ?? key;
	if (vars) {
		for (const [k, v] of Object.entries(vars)) {
			value = value.replace(`{${k}}`, String(v));
		}
	}
	return value;
}


```

## config\types.ts

```typescript
/**
 * Central settings schema. Nothing in domain/application/infrastructure
 * reads a literal where a value here could go instead — see
 * docs/ARCHITECTURE.md §6 for the full hardcoded -> configurable map.
 */

export type Locale = "ar" | "en";

export type TafsirResolutionStrategy =
	| "explicit" // an override chosen in a picker for this specific call
	| "lineAliases" // book names/aliases mentioned in the current line's text
	| "favorites" // settings.favoriteBooksIds
	| "default"; // settings.defaultTafsirBookId

export type HeadingLevel = "##" | "###" | "####" | "#####";

export type SearchStrategy =
	| "literal" // PhraseMatcher: query words must appear contiguously, in order
	| "fuzzy"; // FuzzyMatcher: query words may appear anywhere, in any order

/** A tafsir source. Builtin books (data/tafsirBooks.json) and
 *  user-added books (settings.customTafsirBooks) share this exact shape —
 *  a custom source is not a second-class citizen. */
export interface TafsirBookDescriptor {
	id: string;
	name: string;
	aliases: string[];
	/** {bookId}, {surahId}, {ayahId} are substituted at fetch time. */
	urlTemplate: string;
	isBuiltin: boolean;
}

/** A تدبر/أثر category. Builtin categories (data/reflectionCategories.json)
 *  and user-added ones (settings.customReflectionCategories) share this
 *  exact shape. */
export interface ReflectionCategoryDescriptor {
	id: string;
	name: string;
	/** Vault-relative folder this category's per-ayah files live under. */
	folder: string;
	isBuiltin: boolean;
}

/** One Arabic-text normalization rule. Ships with sane defaults in
 *  settings.normalizationRules; fully user-editable from there. */
export interface NormalizationRule {
	id: string;
	description: string;
	/** Regex source (no slashes). Matched literally against normalized text. */
	pattern: string;
	flags: string;
	replacement: string;
	enabled: boolean;
}

export interface PluginConfig {
	// --- Text normalization & verse formatting ---
	stripTashkeel: boolean;
	useOrnateNumbers: boolean;
	/** Ring glyph used to wrap ornate ayah numbers, e.g. "۝". */
	ornateRingGlyph: string;
	/** Verse wrapper glyphs, e.g. "﴿" / "﴾". */
	wrapperStart: string;
	wrapperEnd: string;
	/** Template with {surah} and {verse} placeholders, e.g. "[{surah}:{verse}]".
	 *  Actually compiled into the parser regex AND the output formatter —
	 *  see VerseReference.compile() (fixes the v1 dead-setting bug). */
	referenceFormat: string;
	/** User-editable normalization/substitution rules, seeded from
	 *  data/normalizationRules.json but independent after first load. */
	normalizationRules: NormalizationRule[];

	// --- Qur'anic text styling (Live Preview / Reading view) ---
	quranFontFamily: string;
	quranFontSize: number; // em
	quranLineHeight: number;
	quranColor: string;
	/** Whether ornate ayah numbers get their own highlight class
	 *  (.quran-key-ornate-number) in Live Preview and Reading view.
	 *  Independent of useOrnateNumbers, which controls the character
	 *  substitution itself — this only controls whether that substituted
	 *  text is additionally styled. */
	styleOrnateNumbers: boolean;
	/** Raw CSS appended verbatim after the generated :root variables (see
	 *  applyStyleVariables). Lets a user override .cm-quran-key-text,
	 *  .quran-key-ornate-number, or anything else without editing
	 *  styles.css directly. */
	customCss: string;

	// --- Search & interface ---
	showAnalytics: boolean;
	maxSuggestionResults: number;
	maxSlidingWindowWords: number;
	interfaceLanguage: Locale;
	/** Which matcher SearchQuranVerses delegates to — see SearchStrategy. */
	searchStrategy: SearchStrategy;

	// --- Tafsir ---
	defaultTafsirBookId: string;
	favoriteBooksIds: string[];
	/** User-added sources, merged with the builtin catalogue at runtime. */
	customTafsirBooks: TafsirBookDescriptor[];
	/** Order in which book-resolution strategies are tried (NFR-6). */
	tafsirBookResolutionOrder: TafsirResolutionStrategy[];
	includeAyahTextInTafsir: boolean;
	useHorizontalDivider: boolean;
	rangeHeadingLevel: HeadingLevel;
	bookHeadingLevel: HeadingLevel;
	/** Delay between successive tafsir requests once a range is "long". */
	tafsirFetchDelayMs: number;
	tafsirFetchDelayThreshold: number;

	// --- Reflections (تدبر / أثر) ---
	/** User-added categories, merged with the builtin تدبر/أثر catalogue at
	 *  runtime (see ReflectionCategoryCatalog). */
	customReflectionCategories: ReflectionCategoryDescriptor[];
	/** Default true = a true "move": the original selection is removed
	 *  from the editor once written to every target ayah file. False
	 *  behaves like a copy — the selection stays untouched. */
	deleteSelectionAfterLinkingReflection: boolean;
	reflectionEntryHeadingLevel: HeadingLevel;
	/** Must contain {ayahText}; {surah} and {verse} are also available.
	 *  Builds each per-ayah file's on-disk title — see
	 *  ReflectionFileNameBuilder. */
	reflectionFileNameTemplate: string;
	/** Ayah text inside a file title is truncated at this length (0 = no
	 *  truncation) — some ayat are very long. */
	reflectionFileNameAyahTextMaxLength: number;
}


```

## core\autoPair.ts

```typescript
import { FoldClass } from "./types";

/**
 * Given the text immediately before and after a just-moved cursor,
 * decides whether a class's end symbol should be auto-inserted — the
 * same idea as bracket/quote auto-closing.
 *
 * Deliberately pure (just two small text windows in, an end symbol or
 * null out) so it's unit-testable without a CM6 EditorState; the CM6
 * wiring (live-preview/autoPair.ts) only has to slice the right-sized
 * windows around the cursor and apply the result.
 *
 * Classes whose start and end symbols are identical (e.g. a class using
 * "==" for both) are skipped — auto-pairing symmetric delimiters is
 * ambiguous (is a typed "=" opening or closing?) and would need a
 * separate "type through" behavior this doesn't attempt.
 *
 * Regex-delimiter classes are skipped too: startSymbol/endSymbol are
 * pattern source strings there, not literal text to insert.
 */
export function computeAutoPairEndSymbol(
  precedingText: string,
  followingText: string,
  classes: FoldClass[],
): string | null {
  for (const cls of classes) {
    if (!cls.startSymbol || !cls.endSymbol) continue;
    if (cls.startSymbol === cls.endSymbol) continue;
    if (cls.useRegex) continue; // a regex source string isn't literal text to insert
    if (!precedingText.endsWith(cls.startSymbol)) continue;
    if (followingText.startsWith(cls.endSymbol)) continue; // already paired, don't duplicate
    return cls.endSymbol;
  }
  return null;
}

```

## core\delimiterValidation.ts

```typescript
import { FoldClass } from "./types";

export interface DelimiterCollision {
  classId: string;
  className: string;
  shadowedByClassId: string;
  shadowedByClassName: string;
  reason: "duplicate" | "prefix";
}

/**
 * Finds fold classes whose start symbol can never actually trigger,
 * because an earlier class in the list has an identical or
 * prefix-matching start symbol.
 *
 * The parser tries classes in array order and takes the first
 * text.startsWith() match at each position — so if class A's start
 * symbol is "[" and class B's is "[[", B is unreachable wherever A
 * comes first in the list, since "[[" always starts with "[" too, and
 * A wins the match before B ever gets a chance.
 *
 * Regex-delimiter classes are skipped: comparing two regex source
 * strings as if they were literal text isn't meaningful (and general
 * regex-overlap detection isn't something this attempts).
 */
export function findDelimiterCollisions(classes: FoldClass[]): DelimiterCollision[] {
  const collisions: DelimiterCollision[] = [];

  for (let laterIndex = 0; laterIndex < classes.length; laterIndex++) {
    const later = classes[laterIndex];
    if (!later.startSymbol || later.useRegex) continue;

    for (let earlierIndex = 0; earlierIndex < laterIndex; earlierIndex++) {
      const earlier = classes[earlierIndex];
      if (!earlier.startSymbol || earlier.useRegex) continue;

      if (earlier.startSymbol === later.startSymbol) {
        collisions.push({
          classId: later.id,
          className: later.name,
          shadowedByClassId: earlier.id,
          shadowedByClassName: earlier.name,
          reason: "duplicate",
        });
      } else if (later.startSymbol.startsWith(earlier.startSymbol)) {
        collisions.push({
          classId: later.id,
          className: later.name,
          shadowedByClassId: earlier.id,
          shadowedByClassName: earlier.name,
          reason: "prefix",
        });
      }
    }
  }

  return collisions;
}

export interface InvalidRegexIssue {
  classId: string;
  className: string;
  field: "start" | "end";
  message: string;
}

/**
 * Finds regex-delimiter classes whose start or end pattern doesn't
 * actually compile, so the settings UI can surface it instead of the
 * class just silently never matching anything at parse time.
 */
export function findInvalidRegexClasses(classes: FoldClass[]): InvalidRegexIssue[] {
  const issues: InvalidRegexIssue[] = [];

  for (const cls of classes) {
    if (!cls.useRegex) continue;
    for (const field of ["start", "end"] as const) {
      const source = field === "start" ? cls.startSymbol : cls.endSymbol;
      try {
        new RegExp(source, "y");
      } catch (err) {
        issues.push({
          classId: cls.id,
          className: cls.name,
          field,
          message: err instanceof Error ? err.message : String(err),
        });
      }
    }
  }

  return issues;
}

```

## core\foldTree.ts

```typescript
import { FoldNode } from "./types";

/**
 * Derives a stable identity for every fold node in a parsed document.
 *
 * Identity is (classId + content), NOT position. That's the fix for the
 * old plugin's two state bugs: raw offsets drift as the document is
 * edited and don't survive a reload, and they aren't comparable between
 * Live Preview and Reading view at all. Content-based keys are stable
 * across edits elsewhere in the file, across view-mode switches, and
 * across restarts.
 *
 * Duplicate class+content pairs in the same document (e.g. the same
 * flashcard answer used twice) are disambiguated by occurrence order —
 * call this once across a whole document's root nodes so the ordering
 * is consistent everywhere it's used (Live Preview, Reading view, and
 * commands all parse independently and must agree on the same keys).
 */
export function assignFoldKeys(roots: FoldNode[]): Map<FoldNode, string> {
  const seen = new Map<string, number>();
  const keys = new Map<FoldNode, string>();

  const visit = (nodes: FoldNode[]): void => {
    for (const node of nodes) {
      const base = `${node.classId}::${node.content}`;
      const occurrence = seen.get(base) ?? 0;
      seen.set(base, occurrence + 1);
      keys.set(node, occurrence === 0 ? base : `${base}::${occurrence}`);
      if (node.children.length > 0) visit(node.children);
    }
  };

  visit(roots);
  return keys;
}

/** Flattens a fold tree (roots + all descendants) into one array. */
export function flattenFoldTree(roots: FoldNode[]): FoldNode[] {
  const out: FoldNode[] = [];
  const visit = (nodes: FoldNode[]): void => {
    for (const node of nodes) {
      out.push(node);
      if (node.children.length > 0) visit(node.children);
    }
  };
  visit(roots);
  return out;
}

```

## core\inlineMarkdown.ts

```typescript
export type InlineNode =
  | { type: "text"; value: string }
  | { type: "bold"; children: InlineNode[] }
  | { type: "italic"; children: InlineNode[] }
  | { type: "code"; value: string }
  | { type: "link"; label: InlineNode[]; url: string }
  | { type: "wikilink"; target: string; alias?: string };

/**
 * A small, intentionally limited inline-markdown parser: bold, italic,
 * inline code, [text](url) links, and [[wikilinks]]. No block elements
 * (paragraphs, lists, headings, embeds, tables) — this only ever runs on
 * a single run of inline fold content, so block structure isn't
 * meaningful here.
 *
 * This deliberately doesn't reuse Obsidian's own MarkdownRenderer. That
 * renderer is async and produces block-level output (wrapped in <p>),
 * which would need unwrapping to stay inline and can't be awaited
 * inside a synchronous CM6 widget's toDOM(). A small synchronous parser
 * covers the realistic "make my flashcard answer look nice" case
 * without that async/sync mismatch.
 *
 * No backslash-escaping is supported (e.g. `\*` isn't a literal
 * asterisk) — kept deliberately simple.
 */
export function parseInlineMarkdown(text: string): InlineNode[] {
  const nodes: InlineNode[] = [];
  let buffer = "";
  let i = 0;

  const flush = (): void => {
    if (buffer) {
      nodes.push({ type: "text", value: buffer });
      buffer = "";
    }
  };

  while (i < text.length) {
    const match = matchCode(text, i) ?? matchWikilink(text, i) ?? matchLink(text, i) ?? matchEmphasis(text, i);
    if (match) {
      flush();
      nodes.push(match.node);
      i = match.next;
      continue;
    }
    buffer += text[i];
    i++;
  }

  flush();
  return nodes;
}

interface Match {
  node: InlineNode;
  next: number;
}

function matchCode(text: string, i: number): Match | null {
  if (text[i] !== "`") return null;
  const end = text.indexOf("`", i + 1);
  if (end === -1 || end === i + 1) return null; // no empty code spans
  return { node: { type: "code", value: text.slice(i + 1, end) }, next: end + 1 };
}

function matchWikilink(text: string, i: number): Match | null {
  if (!text.startsWith("[[", i)) return null;
  const end = text.indexOf("]]", i + 2);
  if (end === -1 || end === i + 2) return null;
  const inner = text.slice(i + 2, end);
  const pipeIndex = inner.indexOf("|");
  const node: InlineNode =
    pipeIndex === -1
      ? { type: "wikilink", target: inner }
      : { type: "wikilink", target: inner.slice(0, pipeIndex), alias: inner.slice(pipeIndex + 1) };
  return { node, next: end + 2 };
}

function matchLink(text: string, i: number): Match | null {
  if (text[i] !== "[") return null;
  // Simple (non-nested-bracket) label matching — real markdown allows
  // nested brackets in link labels, but that's a rare enough case to
  // not be worth the extra complexity for inline fold content.
  const labelEnd = text.indexOf("]", i + 1);
  if (labelEnd === -1 || text[labelEnd + 1] !== "(") return null;
  const urlEnd = text.indexOf(")", labelEnd + 2);
  if (urlEnd === -1) return null;
  const label = text.slice(i + 1, labelEnd);
  const url = text.slice(labelEnd + 2, urlEnd);
  return { node: { type: "link", label: parseInlineMarkdown(label), url }, next: urlEnd + 1 };
}

function matchEmphasis(text: string, i: number): Match | null {
  // Two-character markers checked first so "**bold**" isn't misread as
  // an empty italic span followed by more asterisks.
  for (const marker of ["**", "__"]) {
    if (text.startsWith(marker, i)) {
      const end = text.indexOf(marker, i + marker.length);
      if (end !== -1 && end > i + marker.length) {
        return {
          node: { type: "bold", children: parseInlineMarkdown(text.slice(i + marker.length, end)) },
          next: end + marker.length,
        };
      }
    }
  }
  for (const marker of ["*", "_"]) {
    if (text.startsWith(marker, i)) {
      const end = text.indexOf(marker, i + marker.length);
      if (end !== -1 && end > i + marker.length) {
        return {
          node: { type: "italic", children: parseInlineMarkdown(text.slice(i + marker.length, end)) },
          next: end + marker.length,
        };
      }
    }
  }
  return null;
}

```

## core\parser.ts

```typescript
import { FoldClass, FoldNode } from "./types";

interface StackFrame {
  foldClass: FoldClass | null; // null marks the virtual root frame
  index: number; // position of the start symbol within `text`
  matchedStartLength: number; // actual matched length — may differ from startSymbol.length for regex classes
  children: FoldNode[];
}

function compileSticky(source: string): RegExp | null {
  if (!source) return null;
  try {
    return new RegExp(source, "y");
  } catch {
    return null; // invalid pattern — treated as "never matches" rather than crashing the parse
  }
}

/**
 * Parses fold delimiters out of a line of text into a tree of FoldNode.
 *
 * This is a pure function of (classes, text) — no Obsidian API, no
 * global state — so it's unit-testable in isolation and safely reusable
 * from Live Preview, Reading view, and commands alike.
 *
 * Nesting is genuine: an end symbol always closes the innermost
 * currently-open fold (standard nested-bracket matching generalized
 * across however many delimiter pairs are configured). Overlapping,
 * non-nested folds are simply not possible by construction.
 *
 * A class can opt into regex delimiters (FoldClass.useRegex) — start/end
 * are then compiled as sticky (`y` flag) regexes and matched anchored at
 * the current position instead of a literal startsWith(). Everything
 * else about the algorithm (the stack, nesting, alias splitting) stays
 * identical; only how a start/end symbol is recognized changes.
 */
export class FoldParser {
  private compiledRegex = new Map<string, { start: RegExp | null; end: RegExp | null }>();

  constructor(private classes: FoldClass[]) {
    for (const cls of classes) {
      if (!cls.useRegex) continue;
      this.compiledRegex.set(cls.id, {
        start: compileSticky(cls.startSymbol),
        end: compileSticky(cls.endSymbol),
      });
    }
  }

  parseLine(text: string, lineOffset: number): FoldNode[] {
    const root: StackFrame = { foldClass: null, index: -1, matchedStartLength: 0, children: [] };
    const stack: StackFrame[] = [root];
    let i = 0;

    while (i < text.length) {
      const top = stack[stack.length - 1];

      const endLen = top.foldClass ? this.matchLength(top.foldClass, "end", text, i) : null;
      if (top.foldClass && endLen !== null) {
        const frame = stack.pop() as StackFrame;
        const cls = frame.foldClass as FoldClass;
        const from = lineOffset + frame.index;
        const to = lineOffset + i + endLen;
        const innerStart = frame.index + frame.matchedStartLength;
        const raw = text.substring(innerStart, i);
        const { content, alias } = FoldParser.splitContentAndAlias(raw);

        const node: FoldNode = {
          from,
          to,
          contentFrom: lineOffset + innerStart,
          content,
          alias,
          classId: cls.id,
          children: frame.children,
        };
        stack[stack.length - 1].children.push(node);
        i += endLen;
        continue;
      }

      let opened = false;
      for (const cls of this.classes) {
        const startLen = this.matchLength(cls, "start", text, i);
        if (startLen !== null) {
          stack.push({ foldClass: cls, index: i, matchedStartLength: startLen, children: [] });
          i += startLen;
          opened = true;
          break;
        }
      }
      if (!opened) i++;
    }

    // Any still-open frames on the stack are unterminated folds (the user
    // is mid-typing an end symbol) — intentionally dropped, matching the
    // old behaviour of only surfacing complete pairs.
    return root.children;
  }

  /** Length of the match at position i for a class's start/end symbol, or null if none. */
  private matchLength(cls: FoldClass, which: "start" | "end", text: string, i: number): number | null {
    const pattern = which === "start" ? cls.startSymbol : cls.endSymbol;

    if (cls.useRegex) {
      const compiled = this.compiledRegex.get(cls.id);
      const regex = which === "start" ? compiled?.start : compiled?.end;
      if (!regex) return null;
      regex.lastIndex = i;
      const match = regex.exec(text);
      // A zero-length match would never advance `i`, looping forever —
      // treat it as no match at all.
      if (match && match.index === i && match[0].length > 0) return match[0].length;
      return null;
    }

    if (pattern.length > 0 && text.startsWith(pattern, i)) return pattern.length;
    return null;
  }

  /**
   * Splits raw delimiter content into content/alias on the first
   * unescaped "|". A "|" preceded by a backslash is treated as literal
   * and unescaped in the result — so `[=A \| B=]` folds to the content
   * `A | B` with no alias, instead of splitting on that pipe.
   *
   * This only handles the one escape (`\|` → `|`); it isn't a general
   * backslash-escaping grammar, so a literal backslash immediately
   * before a real separator can't itself be escaped. Kept deliberately
   * simple for the one case that actually comes up.
   */
  static splitContentAndAlias(raw: string): { content: string; alias?: string } {
    let sepIndex = -1;
    for (let i = 0; i < raw.length; i++) {
      if (raw[i] === "|" && raw[i - 1] !== "\\") {
        sepIndex = i;
        break;
      }
    }
    const unescape = (s: string): string => s.replace(/\\\|/g, "|");
    if (sepIndex === -1) return { content: unescape(raw) };
    return {
      content: unescape(raw.substring(0, sepIndex)),
      alias: unescape(raw.substring(sepIndex + 1)),
    };
  }
}

```

## core\types.ts

```typescript
export type FoldStyleType = "ghost" | "pill" | "bracket" | "underline" | "badge" | "custom";
export type InteractionMode = "click" | "hover" | "both";
export type CursorLinkMode = "atomicOnCollapse" | "alwaysReveal";
export type HotkeyTarget = "line" | "closest";
export type BorderStyle = "none" | "solid" | "dashed" | "dotted";

/**
 * A single fold "type": a delimiter pair plus how it should look.
 *
 * Kept as one flat shape (rather than a styleType-discriminated union)
 * on purpose: it keeps v1 data.json files loadable without a migration
 * step, and lets the settings UI pre-fill custom-style fields even
 * before a class is switched to styleType "custom". Only styleEngine
 * needs to care about which fields apply for a given styleType.
 */
export interface FoldClass {
  id: string;
  name: string;
  startSymbol: string;
  endSymbol: string;
  /** Interpret startSymbol/endSymbol as regexes instead of literal text. */
  useRegex: boolean;
  styleType: FoldStyleType;
  triggerText: string;
  /** Lucide icon id (see lucide.dev), shown before the trigger text. Empty = no icon. */
  icon: string;
  customTextColor: string;
  customBgColor: string;
  customBorderColor: string;
  customBorderStyle: BorderStyle;
  customBorderWidth: string;
  customBorderRadius: string;
  customPadding: string;
  customFontSize: string;
}

export interface PluginSettings {
  interactionMode: InteractionMode;
  linkCursorToExpansion: CursorLinkMode;
  protectCollapsedBoundaries: boolean;
  hotkeyExpansionTarget: HotkeyTarget;
  hoverCollapseDelay: number;
  autoPairDelimiters: boolean;
  /** A click-expanded fold re-collapses after this many ms. 0 disables it. */
  autoCollapseAfterMs: number;
  classes: FoldClass[];
}

/**
 * A parsed fold instance found in a document. Positions are absolute
 * document offsets. `children` holds folds nested inside this one's
 * content — a real tree, not a flattened/discarded list.
 */
export interface FoldNode {
  from: number;
  to: number;
  /**
   * Absolute offset where raw `content` begins — right after the
   * matched start delimiter. Not necessarily `from + startSymbol.length`:
   * for a regex-based class the actual matched text can be longer or
   * shorter than the pattern source string, so this is recorded
   * directly by the parser rather than recomputed from startSymbol.
   */
  contentFrom: number;
  content: string;
  alias?: string;
  classId: string;
  children: FoldNode[];
}

```

## data\PluginDataStore.ts

```typescript
import { Events, Plugin, TAbstractFile, TFile } from "obsidian";
import { DEFAULT_SETTINGS } from "../settings/defaults";
import { PluginSettings } from "../core/types";
import { PersistedData } from "./types";

const SAVE_DEBOUNCE_MS = 1500;

/**
 * Owns both settings and per-file fold expansion state, persisted
 * together via Obsidian's plugin data.json.
 *
 * This replaces the old plugin's two separate, module-scoped globals
 * (a Set of raw editor offsets for Live Preview, a Set of content
 * strings for Reading view) that leaked state across every open file
 * in the vault. Expansion state here is:
 *   - scoped per file path,
 *   - the single source of truth for both Live Preview and Reading
 *     view (they both read/write through this store instead of
 *     keeping their own copies), and
 *   - persisted to disk, debounced so rapid toggling doesn't hammer
 *     the filesystem.
 *
 * Emits "settings-change" and "expansion-change" (with the affected
 * file path) so editor extensions and the settings tab can react.
 */
export class PluginDataStore extends Events {
  private data: PersistedData = { settings: DEFAULT_SETTINGS, expansions: {} };
  private saveTimer: number | null = null;

  constructor(private plugin: Plugin) {
    super();
  }

  async load(): Promise<void> {
    const raw = (await this.plugin.loadData()) as Record<string, unknown> | null;
    this.data = normalizePersistedData(raw);

    this.plugin.registerEvent(
      this.plugin.app.vault.on("rename", (file, oldPath) => this.handleRename(file, oldPath)),
    );
    this.plugin.registerEvent(
      this.plugin.app.vault.on("delete", (file) => this.handleDelete(file)),
    );
  }

  getSettings(): PluginSettings {
    return this.data.settings;
  }

  async setSettings(settings: PluginSettings): Promise<void> {
    this.data.settings = settings;
    this.trigger("settings-change", settings);
    await this.persist();
  }

  isExpanded(filePath: string, foldKey: string): boolean {
    return this.data.expansions[filePath]?.includes(foldKey) ?? false;
  }

  setExpanded(filePath: string, foldKey: string, expanded: boolean): void {
    const changed = this.applyExpanded(filePath, foldKey, expanded);
    if (!changed) return;
    this.trigger("expansion-change", filePath);
    this.schedulePersist();
  }

  /**
   * Applies several expansion changes for one file as a single unit —
   * one "expansion-change" event and one debounced persist, instead of
   * one per fold. Used by "expand/collapse all", where firing a full
   * CM6 decoration rebuild per fold would be wasteful on a note with
   * many folds.
   */
  setManyExpanded(filePath: string, foldKeys: string[], expanded: boolean): void {
    let anyChanged = false;
    for (const key of foldKeys) {
      if (this.applyExpanded(filePath, key, expanded)) anyChanged = true;
    }
    if (!anyChanged) return;
    this.trigger("expansion-change", filePath);
    this.schedulePersist();
  }

  private applyExpanded(filePath: string, foldKey: string, expanded: boolean): boolean {
    const current = new Set(this.data.expansions[filePath] ?? []);
    const alreadyMatches = expanded ? current.has(foldKey) : !current.has(foldKey);
    if (alreadyMatches) return false;

    if (expanded) current.add(foldKey);
    else current.delete(foldKey);

    if (current.size > 0) this.data.expansions[filePath] = Array.from(current);
    else delete this.data.expansions[filePath];

    return true;
  }

  /** Immediately flushes any pending debounced write. Call on unload. */
  async flush(): Promise<void> {
    if (this.saveTimer !== null) {
      window.clearTimeout(this.saveTimer);
      this.saveTimer = null;
    }
    await this.persist();
  }

  private handleRename(file: TAbstractFile, oldPath: string): void {
    if (!(file instanceof TFile)) return;
    if (this.data.expansions[oldPath]) {
      this.data.expansions[file.path] = this.data.expansions[oldPath];
      delete this.data.expansions[oldPath];
      this.schedulePersist();
    }
  }

  private handleDelete(file: TAbstractFile): void {
    if (!(file instanceof TFile)) return;
    if (this.data.expansions[file.path]) {
      delete this.data.expansions[file.path];
      this.schedulePersist();
    }
  }

  private schedulePersist(): void {
    if (this.saveTimer !== null) window.clearTimeout(this.saveTimer);
    this.saveTimer = window.setTimeout(() => {
      void this.persist();
    }, SAVE_DEBOUNCE_MS);
  }

  private async persist(): Promise<void> {
    this.saveTimer = null;
    await this.plugin.saveData(this.data);
  }
}

/**
 * Accepts either the new `{ settings, expansions }` shape or a v1
 * data.json (a flat settings object with no `expansions` key at all)
 * so upgrading doesn't silently reset a user's configured fold classes.
 */
function normalizePersistedData(raw: Record<string, unknown> | null): PersistedData {
  if (raw && !("settings" in raw) && Array.isArray((raw as { classes?: unknown }).classes)) {
    return {
      settings: backfillClassFields(Object.assign({}, DEFAULT_SETTINGS, raw) as PluginSettings),
      expansions: {},
    };
  }
  const typed = raw as Partial<PersistedData> | null;
  return {
    settings: backfillClassFields(Object.assign({}, DEFAULT_SETTINGS, typed?.settings)),
    expansions: typed?.expansions ?? {},
  };
}

/**
 * Fills in fields added to FoldClass after some classes were already
 * saved (`icon`, `useRegex`) so older data.json files don't leave a
 * literal `undefined` sitting in a settings field.
 */
function backfillClassFields(settings: PluginSettings): PluginSettings {
  return {
    ...settings,
    classes: settings.classes.map((cls) => ({
      ...cls,
      icon: cls.icon ?? "",
      useRegex: cls.useRegex ?? false,
    })),
  };
}

```

## data\types.ts

```typescript
import { PluginSettings } from "../core/types";

export interface PersistedData {
  settings: PluginSettings;
  /** filePath -> array of expanded fold keys (see core/foldTree.ts) */
  expansions: Record<string, string[]>;
}

```

## domain\entities\ReflectionCategory.ts

```typescript
/**
 * A category of personal writing a user links to an ayah or ayah range —
 * their own reflection (تدبر) vs. something they're just recording that
 * isn't their own composition (أثر, a quotation, etc.). Builtin
 * (data/reflectionCategories.json) and user-added (settings) categories
 * share this exact shape, same convention as TafsirBook/TafsirBookDescriptor.
 */
export interface ReflectionCategory {
	readonly id: string;
	readonly name: string;
	/** Vault-relative folder this category's per-ayah files live under,
	 *  e.g. "تدبرات". Created automatically the first time something is
	 *  linked into it. */
	readonly folder: string;
	readonly isBuiltin: boolean;
}

```

## domain\ports\ReflectionFileRepository.ts

```typescript
import type { ReflectionCategory } from "../entities/ReflectionCategory";

export interface ReflectionFileEntry {
	surahId: number;
	surahName: string;
	ayahId: number;
	/** Precomputed file title (no ".md", no folder) — see
	 *  ReflectionFileNameBuilder. Purely cosmetic: the repository never
	 *  uses this to *find* a file, only to *name* a new one — see its
	 *  own doc comment. */
	fileTitle: string;
	/** Fully-formatted Markdown for one dated entry (heading, optional
	 *  range notice, optional quoted passage, the reflection text) —
	 *  built entirely by the application layer; this port only decides
	 *  *where* it's persisted and whether to create vs. append. */
	entryMarkdown: string;
}

/** Persists one تدبر/أثر entry into its per-ayah note file (one file per
 *  ayah under category.folder, e.g. "تدبرات/... .md") — creating the file
 *  (with frontmatter identifying which ayah it belongs to) the first time
 *  an ayah is linked, appending a new dated entry to it on every later
 *  occasion. */
export interface ReflectionFileRepository {
	appendEntry(category: ReflectionCategory, entry: ReflectionFileEntry): Promise<void>;
}

```

## domain\services\ReflectionCategoryCatalog.ts

```typescript
import type { ReflectionCategory } from "../entities/ReflectionCategory";

/**
 * Same builtin+custom merge convention as TafsirCatalog (NFR-1): the
 * shipped تدبر/أثر categories live in data/reflectionCategories.json,
 * merged with settings.customReflectionCategories at runtime so adding a
 * third category (e.g. فائدة) needs no code change — just a Settings
 * entry (its own link command still needs a line in registerCommands.ts,
 * see createLinkReflectionCommand's doc comment).
 */
export class ReflectionCategoryCatalog {
	private readonly categories: readonly ReflectionCategory[];

	constructor(builtin: readonly ReflectionCategory[], custom: readonly ReflectionCategory[]) {
		const byId = new Map<string, ReflectionCategory>();
		for (const c of builtin) byId.set(c.id, c);
		for (const c of custom) byId.set(c.id, c);
		this.categories = Array.from(byId.values());
	}

	all(): readonly ReflectionCategory[] {
		return this.categories;
	}

	byId(id: string): ReflectionCategory | null {
		return this.categories.find((c) => c.id === id) ?? null;
	}
}

```

## domain\services\ReflectionFileNameBuilder.ts

```typescript
const AYAH_TEXT_PLACEHOLDER = "{ayahText}";
const SURAH_PLACEHOLDER = "{surah}";
const VERSE_PLACEHOLDER = "{verse}";

/**
 * Builds the on-disk title for a single ayah's تدبر/أثر file from a
 * user-configurable template (settings.reflectionFileNameTemplate) — same
 * placeholder-substitution convention as VerseReference, just for a
 * filename instead of an inline citation.
 *
 * Defaults to quoting the ayah's own text (plus its reference) rather
 * than the reference alone, per explicit request: the file's title
 * should read as the ayah, not just its address. `{ayahText}` isn't
 * required — a user who prefers the old reference-only titles can set
 * the template to just "{surah} {verse}".
 *
 * File *identity* (which ayah a file belongs to) is never derived from
 * this title — see ObsidianReflectionFileRepository, which keys lookups
 * off frontmatter instead — so changing this template later never
 * orphans/duplicates existing files, only affects new ones.
 */
export class ReflectionFileNameBuilder {
	constructor(private readonly template: string, private readonly maxAyahTextLength: number) {}

	build(surahName: string, ayahId: number, ayahText: string): string {
		const truncated = this.truncate(ayahText.trim());
		return this.template
			.split(AYAH_TEXT_PLACEHOLDER)
			.join(truncated)
			.split(SURAH_PLACEHOLDER)
			.join(surahName)
			.split(VERSE_PLACEHOLDER)
			.join(String(ayahId))
			.replace(/\s{2,}/g, " ")
			.trim();
	}

	private truncate(text: string): string {
		if (this.maxAyahTextLength <= 0 || text.length <= this.maxAyahTextLength) return text;
		return `${text.slice(0, this.maxAyahTextLength).trim()}\u2026`;
	}
}

```

## infrastructure\obsidian\ObsidianReflectionFileRepository.ts

```typescript
import { TFile, TFolder, normalizePath } from "obsidian";
import type { App } from "obsidian";
import type { ReflectionCategory } from "../../domain/entities/ReflectionCategory";
import type { ReflectionFileEntry, ReflectionFileRepository } from "../../domain/ports/ReflectionFileRepository";

/** Characters invalid (or awkward) in filenames across Windows/macOS/Linux. */
function sanitizeFileNameSegment(segment: string): string {
	return segment.replace(/[\\/:*?"<>|]/g, "").trim();
}

/**
 * One note per (category, surah, ayah), e.g. "تدبرات/... .md" — first
 * link to an ayah creates the file (with frontmatter identifying which
 * ayah it is), every later one appends a new dated entry to it.
 *
 * File *identity* is the (surahId, ayah) pair in frontmatter, deliberately
 * not the filename — see ReflectionFileNameBuilder's doc comment — so
 * changing settings.reflectionFileNameTemplate later still finds and
 * appends to the same file instead of spawning a duplicate under the new
 * title.
 */
export class ObsidianReflectionFileRepository implements ReflectionFileRepository {
	constructor(private readonly app: App) {}

	async appendEntry(category: ReflectionCategory, entry: ReflectionFileEntry): Promise<void> {
		await this.ensureFolder(category.folder);

		const existing = this.findExistingFile(category.folder, entry.surahId, entry.ayahId);
		if (existing) {
			const current = await this.app.vault.read(existing);
			await this.app.vault.modify(existing, `${current.trim()}\n\n---\n\n${entry.entryMarkdown}\n`);
			return;
		}

		const path = this.uniquePath(category.folder, entry.fileTitle);
		const frontmatter = [
			"---",
			`surah: "${entry.surahName}"`,
			`surahId: ${entry.surahId}`,
			`ayah: ${entry.ayahId}`,
			`category: ${category.id}`,
			"---",
			"",
			"",
		].join("\n");
		await this.app.vault.create(path, `${frontmatter}${entry.entryMarkdown}\n`);
	}

	private findExistingFile(folderPath: string, surahId: number, ayahId: number): TFile | null {
		const folder = this.app.vault.getAbstractFileByPath(normalizePath(folderPath));
		if (!(folder instanceof TFolder)) return null;
		for (const child of folder.children) {
			if (!(child instanceof TFile) || child.extension !== "md") continue;
			const frontmatter = this.app.metadataCache.getFileCache(child)?.frontmatter;
			if (frontmatter?.surahId === surahId && frontmatter?.ayah === ayahId) return child;
		}
		return null;
	}

	private uniquePath(folderPath: string, title: string): string {
		const base = sanitizeFileNameSegment(title) || "تدبر";
		let candidate = normalizePath(`${folderPath}/${base}.md`);
		let suffix = 2;
		// Extremely unlikely (two different ayahs producing an identical
		// truncated title), but avoid silently overwriting if it happens.
		while (this.app.vault.getAbstractFileByPath(candidate)) {
			candidate = normalizePath(`${folderPath}/${base} (${suffix}).md`);
			suffix++;
		}
		return candidate;
	}

	/** Obsidian's `createFolder` fails if the parent segment doesn't exist
	 *  yet, and has no recursive option — walk the path one segment at a
	 *  time, creating whatever's missing. */
	private async ensureFolder(folderPath: string): Promise<void> {
		const normalized = normalizePath(folderPath);
		if (this.app.vault.getAbstractFileByPath(normalized)) return;

		const segments = normalized.split("/").filter(Boolean);
		let current = "";
		for (const segment of segments) {
			current = current ? `${current}/${segment}` : segment;
			if (!this.app.vault.getAbstractFileByPath(current)) {
				try {
					await this.app.vault.createFolder(current);
				} catch (_error) {
					// Benign race (e.g. another call just created it) — the
					// getAbstractFileByPath check on the next segment (or the
					// caller's own path) is what actually matters.
				}
			}
		}
	}
}

```

## live-preview\autoPair.ts

```typescript
import { EditorSelection, EditorState, Extension, Transaction } from "@codemirror/state";
import { computeAutoPairEndSymbol } from "../core/autoPair";
import { PluginDataStore } from "../data/PluginDataStore";

/**
 * Auto-inserts a class's end symbol once its start symbol has just been
 * typed, cursor left sitting between the two — mirrors how Obsidian
 * already auto-closes brackets and quotes.
 *
 * Scoped deliberately narrowly to avoid surprising edits: only plain
 * typing (isUserEvent("input.type")) with a single caret, no selection.
 * Paste, multi-cursor edits, and wrapping a selection by typing a start
 * symbol are all left alone for now.
 *
 * Not gated on Live Preview — typing convenience should work in Source
 * Mode too, unlike the fold-collapsing decorations themselves.
 */
export function createAutoPairBehavior(dataStore: PluginDataStore): Extension {
  return EditorState.transactionFilter.of((tr: Transaction) => {
    if (!tr.docChanged) return tr;
    if (!tr.isUserEvent("input.type")) return tr;
    if (!tr.selection || tr.selection.ranges.length !== 1 || !tr.selection.main.empty) return tr;

    const settings = dataStore.getSettings();
    if (!settings.autoPairDelimiters || settings.classes.length === 0) return tr;

    const cursor = tr.selection.main.head;
    const maxStartLen = Math.max(0, ...settings.classes.map((c) => c.startSymbol.length));
    const maxEndLen = Math.max(0, ...settings.classes.map((c) => c.endSymbol.length));
    if (maxStartLen === 0) return tr;

    const precedingText = tr.newDoc.sliceString(Math.max(0, cursor - maxStartLen), cursor);
    const followingText = tr.newDoc.sliceString(cursor, Math.min(tr.newDoc.length, cursor + maxEndLen));

    const endSymbol = computeAutoPairEndSymbol(precedingText, followingText, settings.classes);
    if (!endSymbol) return tr;

    return [
      tr,
      {
        changes: { from: cursor, insert: endSymbol },
        selection: EditorSelection.cursor(cursor),
        userEvent: "input.complete",
      },
    ];
  });
}

```

## live-preview\cursorBehavior.ts

```typescript
import { EditorSelection, EditorState, Extension, Transaction } from "@codemirror/state";
import { editorInfoField, editorLivePreviewField } from "obsidian";
import { FoldParser } from "../core/parser";
import { assignFoldKeys } from "../core/foldTree";
import { PluginDataStore } from "../data/PluginDataStore";

/**
 * When linkCursorToExpansion is "atomicOnCollapse", makes a collapsed
 * fold act like a single atomic character for cursor movement — landing
 * inside one snaps the cursor to whichever boundary it's closer to,
 * instead of letting the caret sit inside hidden text.
 */
export function createCursorBehavior(dataStore: PluginDataStore): Extension {
  return EditorState.transactionFilter.of((tr: Transaction) => {
    if (!tr.selection) return tr;

    const settings = dataStore.getSettings();
    if (settings.linkCursorToExpansion !== "atomicOnCollapse") return tr;
    if (!tr.state.field(editorLivePreviewField, false)) return tr;

    const filePath = tr.state.field(editorInfoField, false)?.file?.path;
    if (!filePath) return tr;

    const parser = new FoldParser(settings.classes);
    const prevHead = tr.startState.selection.main.head;
    let changed = false;

    const mapped = tr.selection.ranges.map((range) => {
      try {
        const line = tr.state.doc.lineAt(range.head);
        const nodes = parser.parseLine(line.text, line.from);
        // Line-scoped keys, not whole-document ones: this runs on every
        // cursor move, so a full-document parse here isn't worth the
        // cost. The only effect of a mismatch is that atomic-skip could
        // be slightly wrong for a fold whose class+content is duplicated
        // elsewhere in the file — a cosmetic edge case, not a data issue.
        const keys = assignFoldKeys(nodes);

        for (const node of nodes) {
          if (node.content === "") continue;
          if (prevHead > node.from && prevHead < node.to) continue; // already inside — let free editing continue

          const key = keys.get(node) as string;
          if (dataStore.isExpanded(filePath, key)) continue; // expanded folds aren't atomic

          if (range.head > node.from && range.head < node.to) {
            changed = true;
            if (prevHead <= node.from) return EditorSelection.cursor(node.to);
            if (prevHead >= node.to) return EditorSelection.cursor(node.from);
            return range.head - node.from > node.to - range.head
              ? EditorSelection.cursor(node.to)
              : EditorSelection.cursor(node.from);
          }
        }
      } catch {
        // malformed/mid-edit line — fall through and leave this range alone
      }
      return range;
    });

    return changed ? [tr, { selection: EditorSelection.create(mapped) }] : tr;
  });
}

```

## live-preview\effects.ts

```typescript
import { StateEffect } from "@codemirror/state";

/**
 * Forces the fold StateField to rebuild its decorations from the
 * PluginDataStore. Dispatched whenever expansion state changes for the
 * file this editor is showing (including changes made from a different
 * pane, or from Reading view) or when settings are edited.
 *
 * There is deliberately no "toggle" effect here — toggling a fold no
 * longer flows through CM6's dispatch cycle at all. It's a direct write
 * to PluginDataStore (see render/domBuilder.ts's onToggle), which is
 * the single source of truth; this effect just tells already-open
 * editors to re-read it.
 */
export const refreshDecorationsEffect = StateEffect.define<null>();

```

## live-preview\index.ts

```typescript
import { Extension, Prec } from "@codemirror/state";
import { App } from "obsidian";
import { FoldClass } from "../core/types";
import { PluginDataStore } from "../data/PluginDataStore";
import { createFoldStateField } from "./stateField";
import { createCursorBehavior } from "./cursorBehavior";
import { createAutoPairBehavior } from "./autoPair";

export function createLivePreviewExtension(
  dataStore: PluginDataStore,
  classesById: () => Map<string, FoldClass>,
  app: App,
): Extension {
  return [
    Prec.highest(createFoldStateField(dataStore, classesById, app)),
    createCursorBehavior(dataStore),
    createAutoPairBehavior(dataStore),
  ];
}

export { refreshDecorationsEffect } from "./effects";

```

## live-preview\stateField.ts

```typescript
import { EditorState, Range, StateField } from "@codemirror/state";
import { Decoration, DecorationSet, EditorView } from "@codemirror/view";
import { App, editorInfoField, editorLivePreviewField } from "obsidian";
import { FoldParser } from "../core/parser";
import { assignFoldKeys } from "../core/foldTree";
import { FoldClass, FoldNode, PluginSettings } from "../core/types";
import { FoldRenderContext } from "../render/domBuilder";
import { PluginDataStore } from "../data/PluginDataStore";
import { refreshDecorationsEffect } from "./effects";
import { FoldWidget } from "./widget";

function getFilePath(state: EditorState): string | null {
  return state.field(editorInfoField, false)?.file?.path ?? null;
}

function collectDocNodes(state: EditorState, settings: PluginSettings): FoldNode[] {
  const parser = new FoldParser(settings.classes);
  const startSymbols = settings.classes.map((c) => c.startSymbol).filter((s) => s.length > 0);
  if (startSymbols.length === 0) return [];

  const nodes: FoldNode[] = [];
  for (let i = 1; i <= state.doc.lines; i++) {
    const line = state.doc.line(i);
    if (!startSymbols.some((s) => line.text.includes(s))) continue;
    nodes.push(...parser.parseLine(line.text, line.from));
  }
  return nodes;
}

/**
 * A collapsed fold should fall back to showing raw markdown (no
 * decoration at all) whenever the cursor is actively inside or right at
 * its boundary, so the delimiters stay editable. Boundary touches are
 * still allowed through once the fold is already expanded — standing at
 * the edge of visible content isn't "entering" a hidden region the same
 * way it is for a collapsed one.
 */
function selectionTouchesFold(
  state: EditorState,
  node: FoldNode,
  expanded: boolean,
  settings: PluginSettings,
): boolean {
  for (const range of state.selection.ranges) {
    if (range.head > node.from && range.head < node.to) return true;
    if (range.head === node.from || range.head === node.to) {
      if (!settings.protectCollapsedBoundaries || expanded) return true;
    }
    if (settings.linkCursorToExpansion === "alwaysReveal") {
      if (range.from <= node.to && range.to >= node.from) return true;
    }
  }
  return false;
}

function buildDecorations(
  state: EditorState,
  dataStore: PluginDataStore,
  classesById: Map<string, FoldClass>,
  app: App,
): DecorationSet {
  const filePath = getFilePath(state);
  if (filePath === null) return Decoration.none;

  const settings = dataStore.getSettings();
  const rootNodes = collectDocNodes(state, settings);
  if (rootNodes.length === 0) return Decoration.none;

  const foldKeys = assignFoldKeys(rootNodes);
  const ctx: FoldRenderContext = {
    classesById,
    foldKeys,
    settings,
    app,
    sourcePath: filePath,
    isExpanded: (key) => dataStore.isExpanded(filePath, key),
    onToggle: (key) => dataStore.setExpanded(filePath, key, !dataStore.isExpanded(filePath, key)),
  };

  const ranges: Range<Decoration>[] = [];
  for (const node of rootNodes) {
    const key = foldKeys.get(node) as string;
    const expanded = dataStore.isExpanded(filePath, key);
    if (selectionTouchesFold(state, node, expanded, settings)) continue;
    ranges.push(Decoration.replace({ widget: new FoldWidget(node, ctx, expanded) }).range(node.from, node.to));
  }

  return Decoration.set(ranges, true);
}

export function createFoldStateField(
  dataStore: PluginDataStore,
  classesById: () => Map<string, FoldClass>,
  app: App,
): StateField<DecorationSet> {
  return StateField.define<DecorationSet>({
    create(state) {
      if (!state.field(editorLivePreviewField, false)) return Decoration.none;
      return buildDecorations(state, dataStore, classesById(), app);
    },
    update(deco, tr) {
      if (!tr.state.field(editorLivePreviewField, false)) return Decoration.none;

      const forcedRefresh = tr.effects.some((e) => e.is(refreshDecorationsEffect));
      const selectionChanged = !tr.startState.selection.eq(tr.state.selection);

      if (tr.docChanged || forcedRefresh || selectionChanged) {
        return buildDecorations(tr.state, dataStore, classesById(), app);
      }
      return deco.map(tr.changes);
    },
    provide: (field) => EditorView.decorations.from(field),
  });
}

```

## live-preview\widget.ts

```typescript
import { WidgetType } from "@codemirror/view";
import { FoldNode } from "../core/types";
import { FoldRenderContext, renderFoldNode } from "../render/domBuilder";

/**
 * A thin CM6 adapter: all of the actual DOM construction, styling, and
 * event wiring is shared with Reading view via renderFoldNode. This
 * widget's only job is satisfying WidgetType's contract (eq/toDOM/
 * ignoreEvent) and reusing DOM across redraws where possible.
 */
export class FoldWidget extends WidgetType {
  constructor(
    private readonly node: FoldNode,
    private readonly ctx: FoldRenderContext,
    private readonly expanded: boolean,
  ) {
    super();
  }

  eq(other: FoldWidget): boolean {
    return (
      other.node.from === this.node.from &&
      other.node.to === this.node.to &&
      other.node.content === this.node.content &&
      other.node.classId === this.node.classId &&
      other.node.alias === this.node.alias &&
      other.expanded === this.expanded &&
      other.ctx.settings === this.ctx.settings
    );
  }

  toDOM(): HTMLElement {
    return renderFoldNode(this.node, this.ctx);
  }

  ignoreEvent(): boolean {
    // The widget's own click/hover handlers manage everything; don't let
    // CM6 additionally try to interpret clicks as cursor placement.
    return true;
  }
}

```

## main.ts

```typescript
import { Plugin } from "obsidian";
import type { Editor } from "obsidian";
import type { Extension } from "@codemirror/state";

import { DEFAULT_SETTINGS, migrateLegacySettings } from "./config/defaults";
import type { PluginConfig } from "./config/types";
import type { TafsirBook } from "./domain/entities/TafsirBook";
import type { ReflectionCategory } from "./domain/entities/ReflectionCategory";
import { ArabicNormalizer } from "./domain/services/ArabicNormalizer";
import { PhraseMatcher } from "./domain/services/PhraseMatcher";
import { FuzzyMatcher } from "./domain/services/FuzzyMatcher";
import { SlidingWindowSearch } from "./domain/services/SlidingWindowSearch";
import { SnippetExtractor } from "./domain/services/SnippetExtractor";
import { OrnateNumberConverter } from "./domain/services/OrnateNumberConverter";
import { VerseOutputFormatter, type FormattingOptions } from "./domain/services/VerseOutputFormatter";
import { TafsirCatalog } from "./domain/services/TafsirCatalog";
import { ReflectionCategoryCatalog } from "./domain/services/ReflectionCategoryCatalog";
import { ReflectionFileNameBuilder } from "./domain/services/ReflectionFileNameBuilder";
import { VerseReference } from "./domain/value-objects/VerseReference";

import { SearchQuranVerses } from "./application/use-cases/SearchQuranVerses";
import { AnalyzeLineContext } from "./application/use-cases/AnalyzeLineContext";
import { ExtractAndInsertVerse } from "./application/use-cases/ExtractAndInsertVerse";
import { ToggleSnippetView } from "./application/use-cases/ToggleSnippetView";
import { FetchAndInsertTafsir, type TafsirFormattingOptions } from "./application/use-cases/FetchAndInsertTafsir";
import { LinkReflectionToVerses, type ReflectionLinkOptions } from "./application/use-cases/LinkReflectionToVerses";
import { RemoveQuranReference } from "./application/use-cases/RemoveQuranReference";
import { ConvertReferenceToFootnote } from "./application/use-cases/ConvertReferenceToFootnote";
import { StripTashkeel } from "./application/use-cases/StripTashkeel";

import { ObsidianQuranRepository } from "./infrastructure/obsidian/ObsidianQuranRepository";
import { ObsidianEditorAdapter } from "./infrastructure/obsidian/ObsidianEditorAdapter";
import { ObsidianNoticeAdapter } from "./infrastructure/obsidian/ObsidianNoticeAdapter";
import { ObsidianReflectionFileRepository } from "./infrastructure/obsidian/ObsidianReflectionFileRepository";
import {
	applyStyleVariables,
	createMarkdownPostProcessor,
	createOrnateNumberHighlightExtension,
	createOrnateNumberPostProcessor,
	createQuranHighlightExtension,
} from "./infrastructure/obsidian/QuranHighlightExtension";
import { HttpTafsirRepository } from "./infrastructure/http/HttpTafsirRepository";
import { InMemoryInsertionMemento } from "./infrastructure/memory/InMemoryInsertionMemento";

import type { AppServices } from "./presentation/AppServices";
import { registerAllCommands } from "./presentation/commands/registerCommands";
import { QuranKeySettingsTab, type SettingsHost } from "./presentation/settings/QuranKeySettingsTab";

import builtinTafsirBooksData from "../data/tafsirBooks.json";
import builtinReflectionCategoriesData from "../data/reflectionCategories.json";

export default class QuranKeyPlugin extends Plugin implements SettingsHost {
	settings: PluginConfig = DEFAULT_SETTINGS;

	private repository!: ObsidianQuranRepository;
	private readonly tafsirRepository = new HttpTafsirRepository();
	private readonly notice = new ObsidianNoticeAdapter();
	private readonly memento = new InMemoryInsertionMemento();
	private styleEl!: HTMLStyleElement;
	/** Mutated in place (not reassigned) so registerEditorExtension's
	 *  reference stays valid — see refreshHighlightExtension(). */
	private readonly editorExtension: Extension[] = [];

	services!: AppServices;

	async onload(): Promise<void> {
		await this.loadSettings();

		this.repository = new ObsidianQuranRepository(this.app.vault, new ArabicNormalizer(this.settings.normalizationRules));
		await this.repository.loadAll();

		this.initStyleSheet();
		this.rebuildCoreServices();
		this.refreshHighlightExtension();
		this.registerEditorExtension(this.editorExtension);

		this.registerMarkdownPostProcessor((el) => {
			createMarkdownPostProcessor(this.settings.wrapperStart, this.settings.wrapperEnd)(el);
			if (this.settings.styleOrnateNumbers) {
				createOrnateNumberPostProcessor(this.settings.ornateRingGlyph)(el);
			}
		});

		this.addSettingTab(new QuranKeySettingsTab(this.app, this, this.services));
		registerAllCommands(this, this.services);
	}

	onunload(): void {
		this.styleEl?.remove();
	}

	async loadSettings(): Promise<void> {
		const raw = migrateLegacySettings(await this.loadData());
		this.settings = Object.assign({}, DEFAULT_SETTINGS, raw);
	}

	async saveSettings(): Promise<void> {
		await this.saveData(this.settings);
		// Cheap (a handful of regex compiles + remapping the bundled demo
		// corpus) — always rebuilding on every save is simpler than tracking
		// exactly which fields are "structural"; see docs/ARCHITECTURE.md §2.
		this.rebuildCoreServices();
		this.refreshHighlightExtension();
		this.refreshStyles();
	}

	private initStyleSheet(): void {
		this.styleEl = document.createElement("style");
		this.styleEl.id = "quran-key-dynamic-styles";
		document.head.appendChild(this.styleEl);
		this.refreshStyles();
	}

	private refreshStyles(): void {
		applyStyleVariables(this.styleEl, this.settings);
	}

	/** CodeMirror extensions aren't mutable in place once constructed, but
	 *  Obsidian's `registerEditorExtension` keeps the *array reference* it
	 *  was given live — mutating this array's contents and calling
	 *  `workspace.updateOptions()` is the documented way to hot-swap a
	 *  registered extension (e.g. after the wrapper glyphs change). */
	private refreshHighlightExtension(): void {
		this.editorExtension.length = 0;
		this.editorExtension.push(createQuranHighlightExtension(this.settings.wrapperStart, this.settings.wrapperEnd));
		if (this.settings.styleOrnateNumbers) {
			this.editorExtension.push(createOrnateNumberHighlightExtension(this.settings.ornateRingGlyph));
		}
		this.app.workspace.updateOptions();
	}

	/** Rebuilds every service compiled from a setting (normalization
	 *  rules, the reference-format template, wrapper glyphs) so structural
	 *  changes take effect immediately — no plugin reload required. This
	 *  is the composition root; nothing outside this method calls `new`
	 *  on a concrete adapter or use case. */
	private rebuildCoreServices(): void {
		const normalizer = new ArabicNormalizer(this.settings.normalizationRules);
		this.repository = new ObsidianQuranRepository(this.app.vault, normalizer);
		void this.repository.loadAll(); // bundled data: effectively synchronous

		const reference = VerseReference.compile(this.settings.referenceFormat);
		const phraseMatcher = new PhraseMatcher(normalizer);
		const fuzzyMatcher = new FuzzyMatcher(normalizer);
		const slidingWindow = new SlidingWindowSearch(
			normalizer,
			phraseMatcher,
			this.settings.wrapperStart,
			this.settings.wrapperEnd,
			this.settings.maxSlidingWindowWords
		);
		const snippetExtractor = new SnippetExtractor(normalizer, this.settings.wrapperStart, this.settings.wrapperEnd);
		const ornateConverter = new OrnateNumberConverter(this.settings.ornateRingGlyph);
		const formatter = new VerseOutputFormatter(ornateConverter, reference, (text) => normalizer.stripTashkeel(text));
		const toggle = new ToggleSnippetView(snippetExtractor, formatter);

		const builtinBooks = builtinTafsirBooksData as unknown as TafsirBook[];
		const catalog = new TafsirCatalog(builtinBooks, this.settings.customTafsirBooks as unknown as TafsirBook[]);

		const builtinReflectionCategories = builtinReflectionCategoriesData as unknown as ReflectionCategory[];
		const reflectionCatalog = new ReflectionCategoryCatalog(
			builtinReflectionCategories,
			this.settings.customReflectionCategories as unknown as ReflectionCategory[]
		);
		const reflectionFileNameBuilder = new ReflectionFileNameBuilder(
			this.settings.reflectionFileNameTemplate,
			this.settings.reflectionFileNameAyahTextMaxLength
		);
		const reflectionFiles = new ObsidianReflectionFileRepository(this.app);

		const getFormattingOptions = (): FormattingOptions => ({
			wrapperStart: this.settings.wrapperStart,
			wrapperEnd: this.settings.wrapperEnd,
			useOrnateNumbers: this.settings.useOrnateNumbers,
			stripTashkeelOnOutput: this.settings.stripTashkeel,
		});

		const linkReflection = new LinkReflectionToVerses(
			this.repository,
			normalizer,
			reference,
			formatter,
			reflectionFileNameBuilder,
			reflectionFiles
		);

		const extract = new ExtractAndInsertVerse(
			this.repository,
			normalizer,
			phraseMatcher,
			slidingWindow,
			snippetExtractor,
			formatter,
			reference,
			this.memento,
			toggle,
			this.settings.wrapperStart,
			this.settings.wrapperEnd,
			getFormattingOptions
		);

		const search = new SearchQuranVerses(
			this.repository,
			phraseMatcher,
			fuzzyMatcher,
			this.settings.maxSuggestionResults,
			this.settings.searchStrategy
		);
		const analyzeContext = new AnalyzeLineContext(this.repository, normalizer, reference, slidingWindow);
		const fetchTafsir = new FetchAndInsertTafsir(this.repository, this.tafsirRepository, catalog, this.notice);
		const removeReference = new RemoveQuranReference(reference);
		const convertToFootnote = new ConvertReferenceToFootnote(reference);
		const stripTashkeel = new StripTashkeel(normalizer);

		const buildTafsirOptions = (): TafsirFormattingOptions => ({
			locale: this.settings.interfaceLanguage,
			wrapperStart: this.settings.wrapperStart,
			wrapperEnd: this.settings.wrapperEnd,
			includeAyahText: this.settings.includeAyahTextInTafsir,
			useHorizontalDivider: this.settings.useHorizontalDivider,
			rangeHeadingLevel: this.settings.rangeHeadingLevel,
			bookHeadingLevel: this.settings.bookHeadingLevel,
			fetchDelayMs: this.settings.tafsirFetchDelayMs,
			fetchDelayThreshold: this.settings.tafsirFetchDelayThreshold,
			resolutionOrder: this.settings.tafsirBookResolutionOrder,
			favoriteBookIds: this.settings.favoriteBooksIds,
			defaultBookId: this.settings.defaultTafsirBookId,
		});

		const buildReflectionOptions = (): ReflectionLinkOptions => ({
			locale: this.settings.interfaceLanguage,
			deleteSelectionAfterLinking: this.settings.deleteSelectionAfterLinkingReflection,
			entryHeadingLevel: this.settings.reflectionEntryHeadingLevel,
			quoteFormattingOptions: getFormattingOptions(),
		});

		const rebuilt: AppServices = {
			app: this.app,
			settings: this.settings,
			repository: this.repository,
			catalog,
			reflectionCatalog,
			normalizer,
			useCases: {
				search,
				analyzeContext,
				extract,
				fetchTafsir,
				removeReference,
				convertToFootnote,
				stripTashkeel,
				linkReflection,
			},
			buildTafsirOptions,
			buildReflectionOptions,
			wrapEditor: (editor: Editor) => new ObsidianEditorAdapter(editor),
			saveSettings: () => this.saveSettings(),
		};

		// Mutate the existing object in place (rather than reassigning
		// this.services) once it exists, so anything holding a reference
		// to it from an earlier rebuild — commands captured once at
		// registerAllCommands() time, the settings tab, an open modal —
		// observes the rebuilt catalog/use-cases/settings immediately
		// instead of a stale snapshot from onload. Reassignment only
		// happens on the very first call, when there's nothing to mutate.
		if (this.services) {
			Object.assign(this.services, rebuilt);
		} else {
			this.services = rebuilt;
		}
	}
}


```

## presentation\AppServices.ts

```typescript
import type { App, Editor } from "obsidian";
import type { PluginConfig } from "../config/types";
import type { EditorPort } from "../domain/ports/EditorPort";
import type { QuranRepository } from "../domain/ports/QuranRepository";
import type { ArabicNormalizer } from "../domain/services/ArabicNormalizer";
import type { TafsirCatalog } from "../domain/services/TafsirCatalog";
import type { ReflectionCategoryCatalog } from "../domain/services/ReflectionCategoryCatalog";
import type { AnalyzeLineContext } from "../application/use-cases/AnalyzeLineContext";
import type { ConvertReferenceToFootnote } from "../application/use-cases/ConvertReferenceToFootnote";
import type { ExtractAndInsertVerse } from "../application/use-cases/ExtractAndInsertVerse";
import type { FetchAndInsertTafsir, TafsirFormattingOptions } from "../application/use-cases/FetchAndInsertTafsir";
import type { LinkReflectionToVerses, ReflectionLinkOptions } from "../application/use-cases/LinkReflectionToVerses";
import type { RemoveQuranReference } from "../application/use-cases/RemoveQuranReference";
import type { SearchQuranVerses } from "../application/use-cases/SearchQuranVerses";
import type { StripTashkeel } from "../application/use-cases/StripTashkeel";

/**
 * The single object presentation code (commands, modals, the settings
 * tab) depends on. Built once in main.ts's composition root and rebuilt
 * (see `main.ts` `rebuildCoreServices`) whenever a setting that affects
 * parsing/formatting changes — presentation code never constructs a
 * concrete adapter or use case itself.
 */
export interface AppServices {
	app: App;
	settings: PluginConfig;
	repository: QuranRepository;
	catalog: TafsirCatalog;
	reflectionCatalog: ReflectionCategoryCatalog;
	normalizer: ArabicNormalizer;
	useCases: {
		search: SearchQuranVerses;
		analyzeContext: AnalyzeLineContext;
		extract: ExtractAndInsertVerse;
		fetchTafsir: FetchAndInsertTafsir;
		removeReference: RemoveQuranReference;
		convertToFootnote: ConvertReferenceToFootnote;
		stripTashkeel: StripTashkeel;
		linkReflection: LinkReflectionToVerses;
	};
	buildTafsirOptions: () => TafsirFormattingOptions;
	buildReflectionOptions: () => ReflectionLinkOptions;
	wrapEditor: (editor: Editor) => EditorPort;
	saveSettings: () => Promise<void>;
}


```

## presentation\commands\definitions\linkReflection.ts

```typescript
import { Notice } from "obsidian";
import type { CommandDefinition } from "../CommandRegistry";
import type { AppServices } from "../../AppServices";
import { QuranSearchModal } from "../../modals/QuranSearchModal";
import { t } from "../../../config/strings";

/**
 * Shared by every reflection category's link command — registerCommands.ts
 * calls this factory once per builtin category id ("tadabbur", "athar"),
 * each producing its own independent command-palette entry, since the
 * linking mechanics are identical and only the target category differs.
 * A custom category added from Settings doesn't automatically get a
 * command (needs its own registerCommands.ts line + a reload) — a
 * reasonable v1 boundary, see QuranKeySettingsTab's reflection-category
 * section.
 */
export function createLinkReflectionCommand(services: AppServices, categoryId: string): CommandDefinition {
	const category = services.reflectionCatalog.byId(categoryId);

	return {
		id: `link-reflection-${categoryId}`,
		name: category ? `Log Selection as ${category.name}` : `Log Selection (${categoryId})`,
		run: (editor) => {
			const locale = services.settings.interfaceLanguage;
			const cat = services.reflectionCatalog.byId(categoryId);
			if (!cat) {
				new Notice(t(locale, "reflection.unknownCategory"));
				return;
			}

			const editorPort = services.wrapEditor(editor);
			const selectedText = editorPort.getSelection().trim();
			if (!selectedText) {
				new Notice(t(locale, "reflection.noSelection"));
				return;
			}
			const from = editorPort.getCursor("from");
			const to = editorPort.getCursor("to");

			const link = (surahId: number, surahName: string, startAyah: number, endAyah: number) =>
				services.useCases.linkReflection.execute(
					editorPort,
					from,
					to,
					selectedText,
					cat,
					surahId,
					surahName,
					startAyah,
					endAyah,
					services.buildReflectionOptions()
				);

			const detected = services.useCases.linkReflection.detectExistingCitation(selectedText);
			if (detected) {
				void link(detected.surahId, detected.surahName, detected.startAyah, detected.endAyah);
				return;
			}

			new QuranSearchModal(services, editor, "", null, null, null, async (ayahs) => {
				if (ayahs.length === 0) return;
				const first = ayahs[0];
				const last = ayahs[ayahs.length - 1];
				await link(first.surahId, first.surahName, first.ayahId, last.ayahId);
			}).open();
		},
	};
}

```

## presentation\commands\registerCommands.ts

```typescript
import type { Plugin } from "obsidian";
import type { AppServices } from "../AppServices";
import { registerCommands as register } from "./CommandRegistry";
import { createOpenGlobalSearchCommand } from "./definitions/openGlobalSearch";
import { createOpenGlobalTafsirCommand } from "./definitions/openGlobalTafsir";
import { createExtractContextCommand } from "./definitions/extractContext";
import { createFetchContextualTafsirCommand } from "./definitions/fetchContextualTafsir";
import { createRemoveReferenceCommand } from "./definitions/removeReference";
import { createConvertToFootnoteCommand } from "./definitions/convertToFootnote";
import { createStripTashkeelCommand } from "./definitions/stripTashkeel";
import { createLinkReflectionCommand } from "./definitions/linkReflection";

/** The plugin's full command inventory. To add a new command: write a
 *  `create*Command(services)` factory next to these (see
 *  docs/ARCHITECTURE.md §8) and add it to this array — nothing else
 *  changes. */
export function registerAllCommands(plugin: Plugin, services: AppServices): void {
	register(plugin, [
		createOpenGlobalSearchCommand(services),
		createOpenGlobalTafsirCommand(services),
		createExtractContextCommand(services),
		createFetchContextualTafsirCommand(services),
		createRemoveReferenceCommand(services),
		createConvertToFootnoteCommand(services),
		createStripTashkeelCommand(services),
		createLinkReflectionCommand(services, "tadabbur"),
		createLinkReflectionCommand(services, "athar"),
	]);
}


```

## presentation\settings\QuranKeySettingsTab.ts

```typescript
import { PluginSettingTab, Setting } from "obsidian";
import type { App, Plugin } from "obsidian";
import type { Locale, PluginConfig, TafsirResolutionStrategy } from "../../config/types";
import type { AppServices } from "../AppServices";
import { SETTINGS_SCHEMA, type SettingFieldDefinition } from "./SettingsSchema";

export interface SettingsHost {
	settings: PluginConfig;
	saveSettings(): Promise<void>;
}

const RESOLUTION_LABELS: Record<TafsirResolutionStrategy, Record<Locale, string>> = {
	explicit: { ar: "اختيار صريح من قائمة", en: "Explicit picker choice" },
	lineAliases: { ar: "أسماء مذكورة في السطر", en: "Names mentioned on the line" },
	favorites: { ar: "الكتب المفضلة", en: "Favorite books" },
	default: { ar: "الكتاب الافتراضي", en: "Default book" },
};

/**
 * Renders SETTINGS_SCHEMA generically, then a handful of composite
 * sections that need add/remove/reorder UI a single `Setting` can't
 * express. `saveSettings()` (passed in via the plugin) also triggers
 * main.ts's core-service rebuild, so structural settings (reference
 * format, wrapper glyphs, normalization rules) take effect immediately.
 */
export class QuranKeySettingsTab extends PluginSettingTab {
	constructor(app: App, private readonly plugin: Plugin & SettingsHost, private readonly services: AppServices) {
		super(app, plugin);
	}

	display(): void {
		const { containerEl } = this;
		containerEl.empty();
		const locale = this.plugin.settings.interfaceLanguage;

		containerEl.createEl("h2", { text: locale === "ar" ? "إعدادات مفتاح القرآن" : "Quran Key Settings" });

		for (const section of SETTINGS_SCHEMA) {
			containerEl.createEl("h3", { text: section.heading[locale] });
			for (const field of section.fields) this.renderField(containerEl, field, locale);
		}

		this.renderDefaultTafsirBook(containerEl, locale);
		this.renderFavorites(containerEl, locale);
		this.renderCustomBooks(containerEl, locale);
		this.renderResolutionOrder(containerEl, locale);
		this.renderNormalizationRules(containerEl, locale);
		this.renderReflectionCategories(containerEl, locale);
		this.renderAdvancedTunables(containerEl, locale);
	}

	private async save(): Promise<void> {
		await this.plugin.saveSettings();
	}

	private renderField(containerEl: HTMLElement, field: SettingFieldDefinition, locale: Locale): void {
		const settings = this.plugin.settings as unknown as Record<string, unknown>;
		const setting = new Setting(containerEl).setName(field.label[locale]).setDesc(field.description[locale]);

		switch (field.type) {
			case "toggle":
				setting.addToggle((toggle) =>
					toggle.setValue(Boolean(settings[field.key])).onChange(async (value) => {
						settings[field.key] = value;
						await this.save();
					})
				);
				break;
			case "text":
				setting.addText((text) =>
					text.setValue(String(settings[field.key])).onChange(async (value) => {
						settings[field.key] = value;
						await this.save();
					})
				);
				break;
			case "textarea":
				setting.addTextArea((textarea) => {
					textarea.setValue(String(settings[field.key])).onChange(async (value) => {
						settings[field.key] = value;
						await this.save();
					});
					textarea.inputEl.rows = 6;
					textarea.inputEl.addClass("quran-key-settings-textarea");
				});
				break;
			case "dropdown":
				setting.addDropdown((dropdown) => {
					for (const opt of field.dropdownOptions ?? []) dropdown.addOption(opt.value, opt.label);
					dropdown.setValue(String(settings[field.key]));
					dropdown.onChange(async (value) => {
						settings[field.key] = value;
						await this.save();
					});
				});
				break;
			case "slider":
				setting.addSlider((slider) => {
					const { min, max, step } = field.slider ?? { min: 0, max: 1, step: 0.1 };
					slider
						.setLimits(min, max, step)
						.setValue(Number(settings[field.key]))
						.setDynamicTooltip()
						.onChange(async (value) => {
							settings[field.key] = value;
							await this.save();
						});
				});
				break;
			case "color":
				setting.addColorPicker((picker) =>
					picker.setValue(String(settings[field.key])).onChange(async (value) => {
						settings[field.key] = value;
						await this.save();
					})
				);
				break;
		}
	}

	private renderDefaultTafsirBook(containerEl: HTMLElement, locale: Locale): void {
		new Setting(containerEl)
			.setName(locale === "ar" ? "الكتاب الافتراضي" : "Default tafsir book")
			.setDesc(
				locale === "ar"
					? "يُستخدم إذا لم تُحلّ أي خطوة أعلاه في ترتيب الأولوية أدناه."
					: "Used when no earlier step in the resolution order below resolves."
			)
			.addDropdown((dropdown) => {
				for (const book of this.services.catalog.all()) dropdown.addOption(book.id, book.name);
				dropdown.setValue(this.plugin.settings.defaultTafsirBookId);
				dropdown.onChange(async (value) => {
					this.plugin.settings.defaultTafsirBookId = value;
					await this.save();
				});
			});
	}

	private renderFavorites(containerEl: HTMLElement, locale: Locale): void {
		const section = containerEl.createEl("details");
		section.createEl("summary", { text: locale === "ar" ? "كتب التفسير المفضلة" : "Favorite tafsir books" });
		const list = section.createDiv();
		for (const book of this.services.catalog.all()) {
			new Setting(list).setName(book.name).addToggle((toggle) =>
				toggle.setValue(this.plugin.settings.favoriteBooksIds.includes(book.id)).onChange(async (value) => {
					const set = new Set(this.plugin.settings.favoriteBooksIds);
					if (value) set.add(book.id);
					else set.delete(book.id);
					this.plugin.settings.favoriteBooksIds = Array.from(set);
					await this.save();
				})
			);
		}
	}

	private renderCustomBooks(containerEl: HTMLElement, locale: Locale): void {
		containerEl.createEl("h3", { text: locale === "ar" ? "مصادر تفسير مخصصة" : "Custom tafsir sources" });
		containerEl.createEl("p", {
			text:
				locale === "ar"
					? "أضف مصدرك الخاص. استخدم {bookId} و{surahId} و{ayahId} داخل الرابط — يتم استبدالها تلقائياً عند الجلب."
					: "Add your own source. Use {bookId}, {surahId}, {ayahId} inside the URL — substituted automatically at fetch time.",
		});

		const list = containerEl.createDiv();
		const renderList = () => {
			list.empty();
			for (const book of this.plugin.settings.customTafsirBooks) {
				new Setting(list)
					.setName(book.name)
					.setDesc(book.urlTemplate)
					.addExtraButton((btn) =>
						btn.setIcon("trash").onClick(async () => {
							this.plugin.settings.customTafsirBooks = this.plugin.settings.customTafsirBooks.filter(
								(b) => b.id !== book.id
							);
							await this.save();
							renderList();
						})
					);
			}
		};
		renderList();

		let newId = "";
		let newName = "";
		let newAliases = "";
		let newUrl = "";
		new Setting(containerEl)
			.setName(locale === "ar" ? "إضافة مصدر جديد" : "Add a new source")
			.addText((t) => t.setPlaceholder("id").onChange((v) => (newId = v)))
			.addText((t) => t.setPlaceholder(locale === "ar" ? "الاسم" : "Name").onChange((v) => (newName = v)))
			.addText((t) =>
				t.setPlaceholder(locale === "ar" ? "أسماء بديلة، مفصولة بفواصل" : "aliases, comma-separated").onChange((v) => (newAliases = v))
			)
			.addText((t) => t.setPlaceholder("https://example.com/tafsir?src={bookId}&s={surahId}&a={ayahId}").onChange((v) => (newUrl = v)))
			.addButton((btn) =>
				btn.setButtonText(locale === "ar" ? "إضافة" : "Add").onClick(async () => {
					if (!newId.trim() || !newName.trim() || !newUrl.trim()) return;
					this.plugin.settings.customTafsirBooks = [
						...this.plugin.settings.customTafsirBooks,
						{
							id: newId.trim(),
							name: newName.trim(),
							aliases: newAliases
								.split(",")
								.map((a) => a.trim())
								.filter(Boolean),
							urlTemplate: newUrl.trim(),
							isBuiltin: false,
						},
					];
					await this.save();
					this.display();
				})
			);
	}

	private renderResolutionOrder(containerEl: HTMLElement, locale: Locale): void {
		containerEl.createEl("h3", { text: locale === "ar" ? "أولوية اختيار كتاب التفسير" : "Tafsir book resolution order" });
		const list = containerEl.createDiv();
		const renderList = () => {
			list.empty();
			const order = this.plugin.settings.tafsirBookResolutionOrder;
			order.forEach((strategy, idx) => {
				const row = new Setting(list).setName(`${idx + 1}. ${RESOLUTION_LABELS[strategy]?.[locale] ?? strategy}`);
				row.addExtraButton((btn) =>
					btn
						.setIcon("arrow-up")
						.setDisabled(idx === 0)
						.onClick(async () => {
							const next = [...order];
							[next[idx - 1], next[idx]] = [next[idx], next[idx - 1]];
							this.plugin.settings.tafsirBookResolutionOrder = next;
							await this.save();
							renderList();
						})
				);
				row.addExtraButton((btn) =>
					btn
						.setIcon("arrow-down")
						.setDisabled(idx === order.length - 1)
						.onClick(async () => {
							const next = [...order];
							[next[idx + 1], next[idx]] = [next[idx], next[idx + 1]];
							this.plugin.settings.tafsirBookResolutionOrder = next;
							await this.save();
							renderList();
						})
				);
			});
		};
		renderList();
	}

	private renderNormalizationRules(containerEl: HTMLElement, locale: Locale): void {
		const details = containerEl.createEl("details");
		details.createEl("summary", { text: locale === "ar" ? "قواعد تطبيع النص العربي (متقدم)" : "Arabic normalization rules (advanced)" });
		const list = details.createDiv();
		const renderList = () => {
			list.empty();
			this.plugin.settings.normalizationRules.forEach((rule, idx) => {
				const row = new Setting(list).setName(rule.description || rule.id).setDesc(`${rule.pattern} -> ${rule.replacement}`);
				row.addToggle((toggle) =>
					toggle.setValue(rule.enabled).onChange(async (value) => {
						const rules = [...this.plugin.settings.normalizationRules];
						rules[idx] = { ...rules[idx], enabled: value };
						this.plugin.settings.normalizationRules = rules;
						await this.save();
					})
				);
				row.addExtraButton((btn) =>
					btn.setIcon("trash").onClick(async () => {
						this.plugin.settings.normalizationRules = this.plugin.settings.normalizationRules.filter((_, i) => i !== idx);
						await this.save();
						renderList();
					})
				);
			});

			let pattern = "";
			let replacement = "";
			let description = "";
			new Setting(list)
				.setName(locale === "ar" ? "إضافة قاعدة" : "Add a rule")
				.addText((t) => t.setPlaceholder(locale === "ar" ? "النمط (بلا علامات /)" : "pattern (no slashes)").onChange((v) => (pattern = v)))
				.addText((t) => t.setPlaceholder(locale === "ar" ? "البديل" : "replacement").onChange((v) => (replacement = v)))
				.addText((t) => t.setPlaceholder(locale === "ar" ? "وصف مختصر" : "short description").onChange((v) => (description = v)))
				.addButton((btn) =>
					btn.setButtonText(locale === "ar" ? "إضافة" : "Add").onClick(async () => {
						if (!pattern.trim()) return;
						this.plugin.settings.normalizationRules = [
							...this.plugin.settings.normalizationRules,
							{
								id: `custom-${Date.now()}`,
								description: description.trim(),
								pattern: pattern.trim(),
								flags: "g",
								replacement,
								enabled: true,
							},
						];
						await this.save();
						renderList();
					})
				);
		};
		renderList();
	}

	private renderReflectionCategories(containerEl: HTMLElement, locale: Locale): void {
		containerEl.createEl("h3", { text: locale === "ar" ? "تصنيفات إضافية للتدبر" : "Additional reflection categories" });
		containerEl.createEl("p", {
			text:
				locale === "ar"
					? "تدبر وأثر مضمّنان دائماً. أضف تصنيفاً جديداً هنا (مثل «فائدة») ليصبح له فولدر خاص — يحتاج أمر ربط مستقل له سطراً في الكود وإعادة تحميل الإضافة."
					: 'Tadabbur and Athar are always builtin. Add a new category here (e.g. "benefit") to give it its own folder — a dedicated link command for it still needs a code change and a plugin reload.',
		});

		const list = containerEl.createDiv();
		const renderList = () => {
			list.empty();
			for (const cat of this.plugin.settings.customReflectionCategories) {
				new Setting(list)
					.setName(cat.name)
					.setDesc(cat.folder)
					.addExtraButton((btn) =>
						btn.setIcon("trash").onClick(async () => {
							this.plugin.settings.customReflectionCategories = this.plugin.settings.customReflectionCategories.filter(
								(c) => c.id !== cat.id
							);
							await this.save();
							renderList();
						})
					);
			}
		};
		renderList();

		let newId = "";
		let newName = "";
		let newFolder = "";
		new Setting(containerEl)
			.setName(locale === "ar" ? "إضافة تصنيف جديد" : "Add a new category")
			.addText((t) => t.setPlaceholder("id").onChange((v) => (newId = v)))
			.addText((t) => t.setPlaceholder(locale === "ar" ? "الاسم" : "Name").onChange((v) => (newName = v)))
			.addText((t) => t.setPlaceholder(locale === "ar" ? "اسم الفولدر" : "Folder name").onChange((v) => (newFolder = v)))
			.addButton((btn) =>
				btn.setButtonText(locale === "ar" ? "إضافة" : "Add").onClick(async () => {
					if (!newId.trim() || !newName.trim() || !newFolder.trim()) return;
					this.plugin.settings.customReflectionCategories = [
						...this.plugin.settings.customReflectionCategories,
						{ id: newId.trim(), name: newName.trim(), folder: newFolder.trim(), isBuiltin: false },
					];
					await this.save();
					renderList();
				})
			);
	}

	private renderAdvancedTunables(containerEl: HTMLElement, locale: Locale): void {
		containerEl.createEl("h3", { text: locale === "ar" ? "قيم متقدمة" : "Advanced tunables" });

		const numberField = (
			key:
				| "maxSlidingWindowWords"
				| "maxSuggestionResults"
				| "tafsirFetchDelayMs"
				| "tafsirFetchDelayThreshold"
				| "reflectionFileNameAyahTextMaxLength",
			label: Record<Locale, string>,
			desc: Record<Locale, string>
		) => {
			new Setting(containerEl)
				.setName(label[locale])
				.setDesc(desc[locale])
				.addText((text) =>
					text.setValue(String(this.plugin.settings[key])).onChange(async (value) => {
						const num = parseInt(value, 10);
						if (!isNaN(num) && num >= 0) {
							this.plugin.settings[key] = num;
							await this.save();
						}
					})
				);
		};

		numberField(
			"maxSlidingWindowWords",
			{ ar: "أقصى عرض لنافذة البحث الانزلاقي", en: "Max sliding-window width" },
			{ ar: "أقصى عدد كلمات يحاول الاكتشاف التلقائي مطابقتها دفعة واحدة.", en: "Largest word-count window the auto-detect fallback tries." }
		);
		numberField(
			"maxSuggestionResults",
			{ ar: "أقصى عدد نتائج مقترحة", en: "Max suggestion results" },
			{ ar: "أقصى عدد آيات تظهر في نوافذ البحث/النطاق.", en: "Cap on suggestions shown in the search/range modals." }
		);
		numberField(
			"tafsirFetchDelayMs",
			{ ar: "تأخير الجلب (ميلي ثانية)", en: "Fetch delay (ms)" },
			{ ar: "التأخير بين طلبات التفسير المتتالية عند طول النطاق.", en: "Delay inserted between consecutive tafsir requests for long ranges." }
		);
		numberField(
			"tafsirFetchDelayThreshold",
			{ ar: "عتبة تفعيل التأخير (عدد الآيات)", en: "Delay threshold (ayah count)" },
			{ ar: "أقل طول نطاق يبدأ عنده تفعيل التأخير أعلاه.", en: "Range length above which the delay above kicks in." }
		);
		numberField(
			"reflectionFileNameAyahTextMaxLength",
			{ ar: "أقصى طول لنص الآية داخل اسم الملف", en: "Max ayah-text length in filename" },
			{
				ar: "يُقتطع نص الآية داخل عنوان الملف عند هذا الطول (٠ = بلا اقتطاع).",
				en: "Ayah text inside the file title is truncated at this length (0 = no truncation).",
			}
		);
	}
}


```

## presentation\settings\SettingsSchema.ts

```typescript
import type { Locale } from "../../config/types";

export type SettingFieldType = "toggle" | "text" | "textarea" | "dropdown" | "slider" | "color";

export interface SettingFieldDefinition {
	key: string;
	type: SettingFieldType;
	label: Record<Locale, string>;
	description: Record<Locale, string>;
	dropdownOptions?: Array<{ value: string; label: string }>;
	slider?: { min: number; max: number; step: number };
}

export interface SettingsSectionDefinition {
	id: string;
	heading: Record<Locale, string>;
	fields: SettingFieldDefinition[];
}

export const HEADING_LEVEL_OPTIONS = [
	{ value: "###", label: "Heading 3 (###)" },
	{ value: "####", label: "Heading 4 (####)" },
	{ value: "#####", label: "Heading 5 (#####)" },
];

/**
 * Every simple (single-control) setting lives here. Composite sections —
 * favorite books, custom tafsir sources, resolution order, normalization
 * rules, numeric tunables — are bespoke renderers in
 * QuranKeySettingsTab.ts because they need add/remove/reorder UI a single
 * `Setting` control can't express; everything else is genuinely additive.
 */
export const SETTINGS_SCHEMA: SettingsSectionDefinition[] = [
	{
		id: "text",
		heading: { ar: "التحكم في النصوص والتخريج", en: "Text handling & output" },
		fields: [
			{
				key: "stripTashkeel",
				type: "toggle",
				label: { ar: "إدراج النص مجرداً من التشكيل", en: "Strip tashkeel on insert" },
				description: {
					ar: "عند التفعيل، تُدرَج الآيات بلا علامات ضبط وتشكيل كحالة افتراضية.",
					en: "When enabled, inserted ayahs have tashkeel/diacritics stripped by default.",
				},
			},
			{
				key: "useOrnateNumbers",
				type: "toggle",
				label: { ar: "استخدام الأرقام المزخرفة", en: "Use ornate numbers" },
				description: {
					ar: "تحويل رقم الآية العادي بين قوسين إلى الرمز المصحفي المزخرف بالأرقام العربية.",
					en: "Converts plain \"(n)\" ayah markers into the ring-glyph ornate style.",
				},
			},
			{
				key: "referenceFormat",
				type: "text",
				label: { ar: "صيغة الإحالة المرجعية", en: "Reference format" },
				description: {
					ar: "يجب أن تحوي {surah} و{verse}، مثل [{surah}:{verse}]. تتحكم فعلياً في التعرف على المرجع وكتابته (راجع ARCHITECTURE.md NFR-3).",
					en: "Must contain {surah} and {verse}, e.g. [{surah}:{verse}]. Actually drives parsing AND output (see docs/ARCHITECTURE.md NFR-3).",
				},
			},
			{
				key: "wrapperStart",
				type: "text",
				label: { ar: "بداية إطار الآية", en: "Verse wrapper — start glyph" },
				description: { ar: "الرمز الذي يفتتح به نص الآية المدرجة.", en: "Glyph that opens an inserted ayah." },
			},
			{
				key: "wrapperEnd",
				type: "text",
				label: { ar: "نهاية إطار الآية", en: "Verse wrapper — end glyph" },
				description: { ar: "الرمز الذي يختتم به نص الآية المدرجة.", en: "Glyph that closes an inserted ayah." },
			},
			{
				key: "ornateRingGlyph",
				type: "text",
				label: { ar: "رمز الرقم المزخرف", en: "Ornate number ring glyph" },
				description: { ar: "الرمز المستخدم مع الأرقام المزخرفة (الافتراضي: ۝).", en: "Glyph used to ring ornate ayah numbers (default: ۝)." },
			},
		],
	},
	{
		id: "search",
		heading: { ar: "البحث والواجهة", en: "Search & interface" },
		fields: [
			{
				key: "showAnalytics",
				type: "toggle",
				label: { ar: "إظهار لوحة التحليلات", en: "Show analytics dashboard" },
				description: {
					ar: "عرض إحصاءات فورية (الإجمالي، الأكثر تكراراً، الأعلى كثافة) أسفل شريط البحث.",
					en: "Live match statistics under the search modal's input.",
				},
			},
			{
				key: "interfaceLanguage",
				type: "dropdown",
				label: { ar: "لغة الواجهة", en: "Interface language" },
				description: {
					ar: "لغة النصوص التفاعلية (البحث، لوحة التحليلات، منتقي التفسير).",
					en: "Language for the plugin's interactive UI text.",
				},
				dropdownOptions: [
					{ value: "ar", label: "العربية" },
					{ value: "en", label: "English" },
				],
			},
			{
				key: "searchStrategy",
				type: "dropdown",
				label: { ar: "آلية البحث عن الآيات", en: "Verse search mechanism" },
				description: {
					ar: "حرفي: يجب أن تظهر كلمات البحث متتالية وبنفس ترتيبها داخل الآية. تقريبي: يكفي أن تظهر كل كلمة في أي مكان بالآية.",
					en: "Literal: search words must appear contiguously and in order within the ayah. Fuzzy: each word just needs to appear anywhere in the ayah.",
				},
				dropdownOptions: [
					{ value: "literal", label: "Literal" },
					{ value: "fuzzy", label: "Fuzzy" },
				],
			},
		],
	},
	{
		id: "tafsir",
		heading: { ar: "إعدادات محرك التفسير السياقي", en: "Tafsir engine" },
		fields: [
			{
				key: "rangeHeadingLevel",
				type: "dropdown",
				label: { ar: "حجم عنوان نطاق الآيات", en: "Range heading level" },
				description: { ar: "مستوى الـ Heading للعنوان الرئيسي للنطاق.", en: "Heading level for the main range heading." },
				dropdownOptions: HEADING_LEVEL_OPTIONS,
			},
			{
				key: "bookHeadingLevel",
				type: "dropdown",
				label: { ar: "حجم عنوان كتاب التفسير", en: "Book heading level" },
				description: { ar: "مستوى الـ Heading لعنوان كل كتاب تفسير على حدة.", en: "Heading level for each book's own heading." },
				dropdownOptions: HEADING_LEVEL_OPTIONS,
			},
			{
				key: "includeAyahTextInTafsir",
				type: "toggle",
				label: { ar: "تضمين نص الآية القرآنية", en: "Include ayah text" },
				description: { ar: "طباعة نص الآية داخل الأقواس قبل متن تفسيرها.", en: "Print the ayah's own text before its commentary." },
			},
			{
				key: "useHorizontalDivider",
				type: "toggle",
				label: { ar: "استخدام فاصل أفقي", en: "Use horizontal divider" },
				description: { ar: "إدراج فاصل (---) بين كتب تفسير متعددة لنفس النطاق.", en: "Insert a '---' divider between multiple books' output." },
			},
		],
	},
	{
		id: "style",
		heading: { ar: "تنسيق مظهر الأقواس القرآنية", en: "Qur'anic text style" },
		fields: [
			{
				key: "quranFontFamily",
				type: "text",
				label: { ar: "نوع الخط المصحفي", en: "Font family" },
				description: { ar: "الخط المستخدم للنص داخل أقواس الآية (مثل 'Amiri').", en: "Font used for text inside the verse wrapper glyphs." },
			},
			{
				key: "quranFontSize",
				type: "slider",
				label: { ar: "حجم الخط", en: "Font size" },
				description: { ar: "حجم خط الآية بوحدة (em) نسبةً لمتن النص.", en: "Ayah font size in em, relative to body text." },
				slider: { min: 0.8, max: 2, step: 0.05 },
			},
			{
				key: "quranLineHeight",
				type: "slider",
				label: { ar: "ارتفاع السطر", en: "Line height" },
				description: { ar: "تباعد الأسطر لمنع تداخل الحركات وعلامات الوقف.", en: "Line spacing to prevent tashkeel/waqf marks overlapping." },
				slider: { min: 1.5, max: 3.5, step: 0.1 },
			},
			{
				key: "quranColor",
				type: "color",
				label: { ar: "لون الآيات", en: "Qur'anic text color" },
				description: { ar: "اللون المميز للشواهد القرآنية داخل الأقواس.", en: "Accent color for Qur'anic quotes inside the wrapper glyphs." },
			},
			{
				key: "styleOrnateNumbers",
				type: "toggle",
				label: { ar: "تنسيق الأرقام المزخرفة", en: "Style ornate numbers" },
				description: {
					ar: "عند التفعيل، يُميَّز الرقم المزخرف بصرياً في المعاينة المباشرة وعرض القراءة عبر الصنف .quran-key-ornate-number، بمعزل عن نص الآية المحيط.",
					en: "When enabled, ornate ayah numbers get their own visual highlight in Live Preview and Reading view via the .quran-key-ornate-number class, independent of the surrounding ayah text.",
				},
			},
			{
				key: "customCss",
				type: "textarea",
				label: { ar: "CSS مخصص", en: "Custom CSS" },
				description: {
					ar: "يُلحق حرفياً بعد المتغيرات المولّدة تلقائياً. صنفان مفيدان: .cm-quran-key-text لنص الآية كاملاً، .quran-key-ornate-number للرقم المزخرف وحده.",
					en: "Appended verbatim after the auto-generated CSS variables. Useful hooks: .cm-quran-key-text for the whole ayah, .quran-key-ornate-number for just the ornate number.",
				},
			},
		],
	},
	{
		id: "reflections",
		heading: { ar: "التدبرات والآثار", en: "Reflections (تدبر / أثر)" },
		fields: [
			{
				key: "deleteSelectionAfterLinkingReflection",
				type: "toggle",
				label: { ar: "نقل النص المحدد بدل نسخه", en: "Move selection instead of copying it" },
				description: {
					ar: "عند التفعيل، يُحذف النص المحدد من مكانه الأصلي بعد كتابته في ملفات الآيات المرتبطة (نقل حقيقي). عند التعطيل يبقى في مكانه (نسخ).",
					en: "When enabled, the selected text is removed from its original note after being written to the linked ayah files (a true move). When disabled it stays in place (a copy).",
				},
			},
			{
				key: "reflectionFileNameTemplate",
				type: "text",
				label: { ar: "صيغة عنوان ملف الآية", en: "Ayah file title format" },
				description: {
					ar: "يجب أن تحوي {ayahText}؛ يمكن أيضاً استخدام {surah} و{verse}. مثال: \"{ayahText} ({surah} {verse})\".",
					en: 'Must contain {ayahText}; {surah} and {verse} are also available, e.g. "{ayahText} ({surah} {verse})".',
				},
			},
			{
				key: "reflectionEntryHeadingLevel",
				type: "dropdown",
				label: { ar: "حجم عنوان كل مُدخل", en: "Entry heading level" },
				description: {
					ar: "مستوى الـ Heading لتاريخ كل تدبر/أثر مُضاف داخل ملف الآية.",
					en: "Heading level for each entry's date inside an ayah's file.",
				},
				dropdownOptions: HEADING_LEVEL_OPTIONS,
			},
		],
	},
];


```

## reading-view\postProcessor.ts

```typescript
import { App, MarkdownPostProcessor, MarkdownPostProcessorContext } from "obsidian";
import { FoldParser } from "../core/parser";
import { assignFoldKeys } from "../core/foldTree";
import { FoldClass, FoldNode } from "../core/types";
import { PluginDataStore } from "../data/PluginDataStore";
import { FoldRenderContext, renderInlineContent } from "../render/domBuilder";

/**
 * Reading view has no persistent editor state to hang decorations off
 * of — it just re-renders HTML from scratch. So this reads/writes
 * expansion state through the same PluginDataStore that Live Preview
 * uses, scoped by ctx.sourcePath (which the old plugin's post-processor
 * received but never used, leaving expansion state keyed by raw content
 * text — shared across every note in the vault that happened to contain
 * identical text).
 *
 * Known limitation: this reads each candidate element's `.innerText`
 * (flattened plain text), which is what lets it detect a fold
 * regardless of what markdown might be inside it — but it also means
 * any rich formatting already applied by Obsidian's own renderer,
 * anywhere in that same element, gets discarded when the element is
 * rebuilt. A version that walks individual text nodes instead would
 * preserve that surrounding formatting, but breaks detecting a fold
 * whose own content contains further markdown — Obsidian's renderer
 * splits the fold's start/end delimiters into two separate, disjoint
 * text nodes the moment it renders something like `**bold**` between
 * them, so a single text node never contains the whole fold to parse.
 * Neither option is strictly better, and this one fails more gracefully
 * (a folded capsule with plain content, vs. a fold not rendering at
 * all), so it's the one kept for now — see the README.
 */
export function createFoldPostProcessor(
  dataStore: PluginDataStore,
  classesById: () => Map<string, FoldClass>,
  app: App,
): MarkdownPostProcessor {
  return (el: HTMLElement, ctx: MarkdownPostProcessorContext) => {
    const settings = dataStore.getSettings();
    const startSymbols = settings.classes.map((c) => c.startSymbol).filter((s) => s.length > 0);
    if (startSymbols.length === 0) return;

    const parser = new FoldParser(settings.classes);
    const filePath = ctx.sourcePath;

    // Parse every candidate element in this post-processor call up front
    // and assign keys across all of them together, THEN render. Doing it
    // per-element (as the old plugin effectively did, just with a
    // different bug) would let two identical-content folds in different
    // paragraphs collide on the same un-disambiguated key. This still
    // isn't whole-document-perfect for very long notes that Reading view
    // renders in more than one post-processor call, but it covers the
    // realistic case (duplicate content within the same rendered chunk)
    // without an async whole-file read on every render.
    const targets: { el: HTMLElement; text: string; nodes: FoldNode[] }[] = [];
    el.querySelectorAll("p, li, span, td, th").forEach((raw) => {
      const target = raw as HTMLElement;
      const text = target.innerText;
      if (!text || !startSymbols.some((s) => text.includes(s))) return;
      const nodes = parser.parseLine(text, 0);
      if (nodes.length > 0) targets.push({ el: target, text, nodes });
    });
    if (targets.length === 0) return;

    const foldKeys = assignFoldKeys(targets.flatMap((t) => t.nodes));

    for (const { el: target, text, nodes } of targets) {
      const renderCtx: FoldRenderContext = {
        classesById: classesById(),
        foldKeys,
        settings,
        app,
        sourcePath: filePath,
        isExpanded: (key) => dataStore.isExpanded(filePath, key),
        onToggle: (key) => dataStore.setExpanded(filePath, key, !dataStore.isExpanded(filePath, key)),
      };
      target.empty();
      renderInlineContent(target, text, 0, nodes, renderCtx);
    }
  };
}

```

## render\domBuilder.ts

```typescript
import { App, setIcon } from "obsidian";
import { FoldClass, FoldNode, PluginSettings } from "../core/types";
import { InlineNode, parseInlineMarkdown } from "../core/inlineMarkdown";
import { applyFoldStyle } from "./styleEngine";

export interface FoldRenderContext {
  classesById: Map<string, FoldClass>;
  foldKeys: Map<FoldNode, string>;
  settings: PluginSettings;
  isExpanded: (foldKey: string) => boolean;
  /** Called after the click handler has already applied the optimistic
   *  local DOM update — responsible for persisting + notifying other views. */
  onToggle: (foldKey: string, node: FoldNode) => void;
  /** Needed for wikilink navigation. Omit in contexts that don't render
   *  interactive links (e.g. tests) — wikilinks just render inert then. */
  app?: App;
  sourcePath?: string;
}

/**
 * Renders a span of plain text interleaved with fold capsules for the
 * top-level nodes found in it. Used both for a whole paragraph
 * (Reading view) and, recursively, for the inside of an expanded fold
 * (nested folds) — the same function either way, so nesting "just
 * works" everywhere without special-casing.
 */
export function renderInlineContent(
  container: HTMLElement,
  text: string,
  textOffset: number,
  nodes: FoldNode[],
  ctx: FoldRenderContext,
): void {
  let cursor = 0;
  for (const node of nodes) {
    const relFrom = node.from - textOffset;
    const relTo = node.to - textOffset;
    if (relFrom > cursor) {
      renderInlineMarkdownRun(container, text.substring(cursor, relFrom), ctx);
    }
    container.appendChild(renderFoldNode(node, ctx));
    cursor = relTo;
  }
  if (cursor < text.length) {
    renderInlineMarkdownRun(container, text.substring(cursor), ctx);
  }
}

/**
 * Parses a run of plain text for a small set of inline markdown
 * (bold/italic/code/links/wikilinks — see core/inlineMarkdown.ts) and
 * appends the result. In Live Preview this is where "rich content
 * inside folds" actually comes from, since fold content there is raw,
 * unrendered source text. In Reading view it's usually a safe no-op:
 * by the time our post-processor sees a paragraph's text, Obsidian's
 * own renderer has already consumed any markdown syntax elsewhere in
 * that paragraph and turned it into real elements — there's nothing
 * left in the plain-text content we read back out to re-parse. See the
 * README for the one case that doesn't cover (formatting *inside* a
 * fold's own content when read via Reading view).
 */
function renderInlineMarkdownRun(container: HTMLElement, text: string, ctx: FoldRenderContext): void {
  for (const node of parseInlineMarkdown(text)) {
    container.appendChild(renderInlineMarkdownNode(node, ctx));
  }
}

function renderInlineMarkdownNode(node: InlineNode, ctx: FoldRenderContext): Node {
  switch (node.type) {
    case "text":
      return document.createTextNode(node.value);
    case "bold": {
      const el = document.createElement("strong");
      for (const child of node.children) el.appendChild(renderInlineMarkdownNode(child, ctx));
      return el;
    }
    case "italic": {
      const el = document.createElement("em");
      for (const child of node.children) el.appendChild(renderInlineMarkdownNode(child, ctx));
      return el;
    }
    case "code": {
      const el = document.createElement("code");
      el.textContent = node.value;
      return el;
    }
    case "link": {
      const el = document.createElement("a");
      el.href = node.url;
      el.target = "_blank";
      el.rel = "noopener";
      for (const child of node.label) el.appendChild(renderInlineMarkdownNode(child, ctx));
      return el;
    }
    case "wikilink": {
      const el = document.createElement("a");
      el.className = "internal-link";
      el.textContent = node.alias ?? node.target;
      if (ctx.app) {
        const app = ctx.app;
        const sourcePath = ctx.sourcePath ?? "";
        el.addEventListener("click", (evt) => {
          evt.preventDefault();
          evt.stopPropagation();
          void app.workspace.openLinkText(node.target, sourcePath, evt.metaKey || evt.ctrlKey);
        });
      }
      return el;
    }
  }
}

/** Renders a single fold node (and, recursively, any nested folds inside it). */
export function renderFoldNode(node: FoldNode, ctx: FoldRenderContext): HTMLElement {
  const foldClass = ctx.classesById.get(node.classId);
  const key = ctx.foldKeys.get(node) ?? `${node.classId}::${node.content}`;
  const expanded = ctx.isExpanded(key);

  const wrapper = document.createElement("span");
  const trigger = document.createElement("span");
  trigger.className = "inline-fold-trigger";
  if (foldClass?.icon) {
    const iconEl = document.createElement("span");
    iconEl.className = "inline-fold-icon";
    setIcon(iconEl, foldClass.icon);
    trigger.appendChild(iconEl);
  }
  const triggerText = node.alias ?? foldClass?.triggerText ?? "?";
  if (triggerText) trigger.appendChild(document.createTextNode(triggerText));

  const content = document.createElement("span");
  content.className = "inline-fold-content";

  if (node.children.length > 0) {
    renderInlineContent(content, node.content, node.contentFrom, node.children, ctx);
  } else {
    renderInlineMarkdownRun(content, node.content, ctx);
  }

  applyFoldStyle(wrapper, foldClass, expanded);
  wrapper.appendChild(trigger);
  wrapper.appendChild(content);
  bindFoldEvents(wrapper, foldClass, ctx, key, node, expanded);

  return wrapper;
}

function bindFoldEvents(
  wrapper: HTMLElement,
  foldClass: FoldClass | undefined,
  ctx: FoldRenderContext,
  key: string,
  node: FoldNode,
  initiallyExpanded: boolean,
): void {
  const mode = ctx.settings.interactionMode;
  let hoverTimer: number | null = null;
  let autoCollapseTimer: number | null = null;
  let expanded = initiallyExpanded;

  const clearAutoCollapseTimer = (): void => {
    if (autoCollapseTimer !== null) {
      window.clearTimeout(autoCollapseTimer);
      autoCollapseTimer = null;
    }
  };

  if (mode === "click" || mode === "both") {
    wrapper.addEventListener("click", (evt) => {
      evt.preventDefault();
      evt.stopPropagation();
      expanded = !expanded;
      applyFoldStyle(wrapper, foldClass, expanded);
      ctx.onToggle(key, node);
      clearAutoCollapseTimer();

      // A click-expanded fold can auto-recollapse after a delay — handy
      // for timed self-testing. Hover-reveal already has its own,
      // separate recollapse-on-mouseleave mechanism and isn't affected.
      if (expanded && ctx.settings.autoCollapseAfterMs > 0) {
        autoCollapseTimer = window.setTimeout(() => {
          autoCollapseTimer = null;
          if (!expanded) return; // user (or another timer) already changed it
          expanded = false;
          applyFoldStyle(wrapper, foldClass, expanded);
          ctx.onToggle(key, node);
        }, ctx.settings.autoCollapseAfterMs);
      }
    });
  }

  if (mode === "hover" || mode === "both") {
    wrapper.addEventListener("mouseenter", () => {
      if (hoverTimer !== null) {
        window.clearTimeout(hoverTimer);
        hoverTimer = null;
      }
      wrapper.classList.add("is-hover-revealed");
    });
    wrapper.addEventListener("mouseleave", () => {
      const delay = ctx.settings.hoverCollapseDelay;
      const clear = (): void => wrapper.classList.remove("is-hover-revealed");
      if (delay > 0) hoverTimer = window.setTimeout(clear, delay);
      else clear();
    });
  }
}

```

## render\styleEngine.ts

```typescript
import { FoldClass } from "../core/types";

const CUSTOM_PROPERTY_MAP: Record<string, keyof FoldClass> = {
  "--fold-text-color": "customTextColor",
  "--fold-bg-color": "customBgColor",
  "--fold-border-color": "customBorderColor",
  "--fold-border-style": "customBorderStyle",
  "--fold-border-width": "customBorderWidth",
  "--fold-border-radius": "customBorderRadius",
  "--fold-padding": "customPadding",
  "--fold-font-size": "customFontSize",
};

/**
 * Applies visual state to an already-built capsule's three elements.
 *
 * This is the ONE place styling logic lives. The old plugin had this
 * exact ghost/pill/bracket/custom branching duplicated near-verbatim in
 * both the CM6 widget and the Reading view post-processor; every future
 * theme or bugfix had to be made twice. Preset themes (ghost/pill/
 * bracket) are plain CSS classes in styles.css — the old `styles.css`
 * was actually dead code, since nothing ever set the
 * `data-inline-capsule-style` body attribute it relied on, and it also
 * couldn't have supported two different styleTypes on screen at once.
 * Only "custom" needs inline styling, since its colors are arbitrary
 * per-class user input — and even then it's expressed as CSS custom
 * properties rather than raw inline styles, so styles.css stays the
 * single source of truth for what each property does.
 */
export function applyFoldStyle(
  wrapper: HTMLElement,
  foldClass: FoldClass | undefined,
  expanded: boolean,
): void {
  const styleType = foldClass?.styleType ?? "pill";
  wrapper.className = `inline-fold-wrapper inline-fold-theme-${styleType}`;
  // Stable per-class hook independent of styleType, so a CSS snippet can
  // target one specific class (e.g. give just "Flashcard Answer" its own
  // look) without needing to fight or duplicate the theme rules.
  if (foldClass) wrapper.classList.add(`inline-fold-class-${foldClass.id}`);
  // Expanded/collapsed and hover-revealed visibility are driven entirely
  // by CSS (see styles.css) via these two classes, deliberately never by
  // element.style.display — inline styles would out-rank the hover CSS
  // rule (equal-or-higher stylesheet specificity can't beat an inline
  // style), which is exactly the trap the old plugin's approach of
  // writing every visual state directly to .style.* made unavoidable.
  wrapper.classList.toggle("is-expanded", expanded);

  if (styleType !== "custom" || !foldClass) return;

  for (const [cssVar, field] of Object.entries(CUSTOM_PROPERTY_MAP)) {
    wrapper.style.setProperty(cssVar, String(foldClass[field]));
  }
}

```

## settings\defaults.ts

```typescript
import { FoldClass, PluginSettings } from "../core/types";

export const DEFAULT_FLASHCARD_CLASS: FoldClass = {
  id: "default-flashcard",
  name: "Flashcard Answer",
  startSymbol: "[=",
  endSymbol: "=]",
  useRegex: false,
  styleType: "pill",
  triggerText: "?",
  icon: "",
  customTextColor: "var(--text-accent)",
  customBgColor: "var(--background-primary-alt)",
  customBorderColor: "var(--interactive-accent)",
  customBorderStyle: "solid",
  customBorderWidth: "1px",
  customBorderRadius: "6px",
  customPadding: "2px 8px",
  customFontSize: "0.95em",
};

export const DEFAULT_SETTINGS: PluginSettings = {
  interactionMode: "both",
  linkCursorToExpansion: "atomicOnCollapse",
  protectCollapsedBoundaries: true,
  hotkeyExpansionTarget: "line",
  hoverCollapseDelay: 200,
  autoPairDelimiters: true,
  autoCollapseAfterMs: 0,
  classes: [DEFAULT_FLASHCARD_CLASS],
};

export function createBlankFoldClass(index: number): FoldClass {
  return {
    id: `class-${Date.now()}`,
    name: `Class (${index})`,
    startSymbol: "[?",
    endSymbol: "?]",
    useRegex: false,
    styleType: "pill",
    triggerText: "??",
    icon: "",
    customTextColor: "var(--text-normal)",
    customBgColor: "var(--background-modifier-form-field)",
    customBorderColor: "var(--background-modifier-border)",
    customBorderStyle: "solid",
    customBorderWidth: "1px",
    customBorderRadius: "12px",
    customPadding: "2px 6px",
    customFontSize: "inherit",
  };
}

```

## settings\SettingsTab.ts

```typescript
import { App, PluginSettingTab, Setting } from "obsidian";
import type InlineFoldPlugin from "../main";
import { PluginDataStore } from "../data/PluginDataStore";
import { createBlankFoldClass } from "./defaults";
import { FoldClass } from "../core/types";
import { findDelimiterCollisions, findInvalidRegexClasses } from "../core/delimiterValidation";

export class SettingsTab extends PluginSettingTab {
  constructor(
    app: App,
    plugin: InlineFoldPlugin,
    private dataStore: PluginDataStore,
    private onChanged: () => void,
  ) {
    super(app, plugin);
  }

  display(): void {
    const { containerEl } = this;
    containerEl.empty();
    containerEl.createEl("h2", { text: "Inline Fold" });

    this.renderGlobalSettings(containerEl);

    containerEl.createEl("hr");
    const header = containerEl.createDiv({ cls: "inline-fold-classes-header" });
    header.createEl("h3", { text: "Fold classes" });
    new Setting(header).addButton((btn) =>
      btn
        .setButtonText("+ Add class")
        .setCta()
        .onClick(async () => {
          const settings = this.dataStore.getSettings();
          settings.classes.push(createBlankFoldClass(settings.classes.length + 1));
          await this.persist(settings);
          this.display();
        }),
    );

    const settings = this.dataStore.getSettings();
    const collisions = findDelimiterCollisions(settings.classes);
    const regexIssues = findInvalidRegexClasses(settings.classes);
    settings.classes.forEach((cls, index) => this.renderClassCard(containerEl, cls, index, collisions, regexIssues));
  }

  private renderGlobalSettings(containerEl: HTMLElement): void {
    const settings = this.dataStore.getSettings();

    new Setting(containerEl)
      .setName("Interaction mode")
      .setDesc("How folds expand: click, hover, or both.")
      .addDropdown((dd) =>
        dd
          .addOption("click", "Click only")
          .addOption("hover", "Hover only")
          .addOption("both", "Both")
          .setValue(settings.interactionMode)
          .onChange(async (value) => {
            settings.interactionMode = value as typeof settings.interactionMode;
            await this.persist(settings);
          }),
      );

    new Setting(containerEl)
      .setName("Cursor behavior over collapsed folds")
      .setDesc("Whether the caret jumps over a collapsed fold or reveals its raw markdown as it approaches.")
      .addDropdown((dd) =>
        dd
          .addOption("atomicOnCollapse", "Jump over (atomic)")
          .addOption("alwaysReveal", "Always reveal on proximity")
          .setValue(settings.linkCursorToExpansion)
          .onChange(async (value) => {
            settings.linkCursorToExpansion = value as typeof settings.linkCursorToExpansion;
            await this.persist(settings);
          }),
      );

    new Setting(containerEl)
      .setName("Protect collapsed boundaries")
      .setDesc("Keep the caret from exposing raw markdown at a fold's edges unless it's already expanded.")
      .addToggle((toggle) =>
        toggle.setValue(settings.protectCollapsedBoundaries).onChange(async (value) => {
          settings.protectCollapsedBoundaries = value;
          await this.persist(settings);
        }),
      );

    new Setting(containerEl)
      .setName("Hotkey expansion target")
      .setDesc('What "Toggle expansion/collapse" affects: every fold on the line, or the closest one to the cursor.')
      .addDropdown((dd) =>
        dd
          .addOption("line", "Whole line")
          .addOption("closest", "Closest fold")
          .setValue(settings.hotkeyExpansionTarget)
          .onChange(async (value) => {
            settings.hotkeyExpansionTarget = value as typeof settings.hotkeyExpansionTarget;
            await this.persist(settings);
          }),
      );

    new Setting(containerEl)
      .setName("Hover collapse delay (ms)")
      .setDesc("Grace period before a hover-revealed fold collapses again after the pointer leaves.")
      .addSlider((slider) =>
        slider
          .setLimits(0, 1000, 50)
          .setValue(settings.hoverCollapseDelay)
          .setDynamicTooltip()
          .onChange(async (value) => {
            settings.hoverCollapseDelay = value;
            await this.persist(settings);
          }),
      );

    new Setting(containerEl)
      .setName("Auto-pair delimiters")
      .setDesc("Typing a class's start symbol automatically inserts its end symbol, cursor left in between.")
      .addToggle((toggle) =>
        toggle.setValue(settings.autoPairDelimiters).onChange(async (value) => {
          settings.autoPairDelimiters = value;
          await this.persist(settings);
        }),
      );

    new Setting(containerEl)
      .setName("Auto-collapse after (ms)")
      .setDesc(
        "A fold expanded by clicking automatically collapses again after this many milliseconds — useful for timed self-testing. 0 disables it. Doesn't affect hover-reveal, which already has its own delay above.",
      )
      .addText((text) =>
        text.setValue(String(settings.autoCollapseAfterMs)).onChange(async (value) => {
          const parsed = Number(value);
          settings.autoCollapseAfterMs = Number.isFinite(parsed) && parsed >= 0 ? Math.round(parsed) : 0;
          await this.persist(settings);
        }),
      );
  }

  private renderClassCard(
    containerEl: HTMLElement,
    cls: FoldClass,
    index: number,
    collisions: ReturnType<typeof findDelimiterCollisions>,
    regexIssues: ReturnType<typeof findInvalidRegexClasses>,
  ): void {
    const settings = this.dataStore.getSettings();
    const card = containerEl.createDiv({ cls: "inline-fold-class-card" });

    const header = card.createDiv({ cls: "inline-fold-class-card-header" });
    header.createEl("h4", { text: cls.name });
    const headerButtons = new Setting(header);
    if (index > 0) {
      headerButtons.addButton((btn) =>
        btn
          .setIcon("arrow-up")
          .setTooltip("Move up")
          .onClick(async () => {
            [settings.classes[index - 1], settings.classes[index]] = [settings.classes[index], settings.classes[index - 1]];
            await this.persist(settings);
            this.display();
          }),
      );
    }
    if (index < settings.classes.length - 1) {
      headerButtons.addButton((btn) =>
        btn
          .setIcon("arrow-down")
          .setTooltip("Move down")
          .onClick(async () => {
            [settings.classes[index], settings.classes[index + 1]] = [settings.classes[index + 1], settings.classes[index]];
            await this.persist(settings);
            this.display();
          }),
      );
    }
    if (settings.classes.length > 1) {
      headerButtons.addButton((btn) =>
        btn
          .setButtonText("Delete")
          .setWarning()
          .onClick(async () => {
            settings.classes.splice(index, 1);
            await this.persist(settings);
            this.display();
          }),
      );
    }

    const ownCollisions = collisions.filter((c) => c.classId === cls.id);
    if (ownCollisions.length > 0) {
      const warning = card.createDiv({ cls: "inline-fold-collision-warning" });
      warning.style.color = "var(--text-warning)";
      warning.style.fontSize = "0.85em";
      warning.style.marginBottom = "8px";
      for (const collision of ownCollisions) {
        const reasonText =
          collision.reason === "duplicate"
            ? `identical to "${collision.shadowedByClassName}"'s start symbol`
            : `starts with "${collision.shadowedByClassName}"'s start symbol`;
        warning.createDiv({
          text: `⚠ Start symbol is ${reasonText}, which appears earlier in the list — this class's fold will never trigger. Reorder or change the delimiter.`,
        });
      }
    }

    const ownRegexIssues = regexIssues.filter((issue) => issue.classId === cls.id);
    if (ownRegexIssues.length > 0) {
      const error = card.createDiv({ cls: "inline-fold-regex-error" });
      error.style.color = "var(--text-error)";
      error.style.fontSize = "0.85em";
      error.style.marginBottom = "8px";
      for (const issue of ownRegexIssues) {
        error.createDiv({ text: `✗ ${issue.field === "start" ? "Start" : "End"} symbol isn't a valid regex: ${issue.message}` });
      }
    }

    new Setting(card).setName("Name").addText((text) =>
      text.setValue(cls.name).onChange(async (value) => {
        cls.name = value || "Unnamed class";
        await this.persist(settings);
      }),
    );

    new Setting(card)
      .setName("Use regex delimiters")
      .setDesc(
        "Interpret the start/end symbols below as regular expressions instead of literal text. Auto-pair and the wrap-selection command aren't available for regex classes.",
      )
      .addToggle((toggle) =>
        toggle.setValue(cls.useRegex).onChange(async (value) => {
          cls.useRegex = value;
          await this.persist(settings);
          this.display();
        }),
      );

    new Setting(card)
      .setName("Start symbol")
      .setDesc(cls.useRegex ? "Regular expression matching the opening delimiter." : "The literal opening delimiter.")
      .addText((text) =>
        text.setValue(cls.startSymbol).onChange(async (value) => {
          cls.startSymbol = value || "[=";
          await this.persist(settings);
        }),
      );

    new Setting(card)
      .setName("End symbol")
      .setDesc(cls.useRegex ? "Regular expression matching the closing delimiter." : "The literal closing delimiter.")
      .addText((text) =>
        text.setValue(cls.endSymbol).onChange(async (value) => {
          cls.endSymbol = value || "=]";
          await this.persist(settings);
        }),
      );

    new Setting(card).setName("Trigger text").addText((text) =>
      text.setValue(cls.triggerText).onChange(async (value) => {
        cls.triggerText = value || "..";
        await this.persist(settings);
      }),
    );

    new Setting(card)
      .setName("Icon (optional)")
      .setDesc("A Lucide icon id (browse names at lucide.dev) shown before the trigger text.")
      .addText((text) =>
        text
          .setPlaceholder("e.g. sparkles")
          .setValue(cls.icon)
          .onChange(async (value) => {
            cls.icon = value;
            await this.persist(settings);
          }),
      );

    new Setting(card).setName("Style").addDropdown((dd) =>
      dd
        .addOption("ghost", "Ghost")
        .addOption("pill", "Pill")
        .addOption("bracket", "Bracket")
        .addOption("underline", "Underline")
        .addOption("badge", "Badge")
        .addOption("custom", "Custom")
        .setValue(cls.styleType)
        .onChange(async (value) => {
          cls.styleType = value as typeof cls.styleType;
          await this.persist(settings);
          this.display();
        }),
    );

    if (cls.styleType === "custom") {
      const panel = card.createDiv({ cls: "inline-fold-custom-style-panel" });
      this.renderCustomStyleFields(panel, cls, settings);
    }
  }

  private renderCustomStyleFields(
    panel: HTMLElement,
    cls: FoldClass,
    settings: ReturnType<PluginDataStore["getSettings"]>,
  ): void {
    const field = (
      name: string,
      get: () => string,
      set: (value: string) => void,
    ): void => {
      new Setting(panel).setName(name).addText((text) =>
        text.setValue(get()).onChange(async (value) => {
          set(value);
          await this.persist(settings);
        }),
      );
    };

    // Text field + a color-picker swatch as a quick-pick convenience.
    // The text field stays the source of truth and keeps accepting
    // anything CSS accepts — including theme variables like
    // "var(--text-accent)", which is what the default class uses so it
    // adapts to the user's Obsidian theme. The swatch can only write
    // plain hex values, so it's an add-on, not a replacement: picking a
    // color overwrites the text field, but typing a variable into the
    // text field isn't reflected back onto the swatch.
    const colorField = (name: string, get: () => string, set: (value: string) => void): void => {
      const setting = new Setting(panel).setName(name);
      setting.addText((text) =>
        text.setValue(get()).onChange(async (value) => {
          set(value);
          await this.persist(settings);
        }),
      );
      const current = get();
      const swatchValue = /^#([0-9a-f]{3}|[0-9a-f]{6})$/i.test(current) ? current : "#000000";
      setting.addColorPicker((picker) =>
        picker.setValue(swatchValue).onChange(async (value) => {
          set(value);
          await this.persist(settings);
          this.display();
        }),
      );
    };

    colorField("Text color", () => cls.customTextColor, (v) => (cls.customTextColor = v || "inherit"));
    colorField("Background color", () => cls.customBgColor, (v) => (cls.customBgColor = v || "transparent"));
    new Setting(panel).setName("Border style").addDropdown((dd) =>
      dd
        .addOption("none", "None")
        .addOption("solid", "Solid")
        .addOption("dashed", "Dashed")
        .addOption("dotted", "Dotted")
        .setValue(cls.customBorderStyle)
        .onChange(async (value) => {
          cls.customBorderStyle = value as typeof cls.customBorderStyle;
          await this.persist(settings);
        }),
    );
    colorField("Border color", () => cls.customBorderColor, (v) => (cls.customBorderColor = v || "transparent"));
    field("Border width", () => cls.customBorderWidth, (v) => (cls.customBorderWidth = v || "1px"));
    field("Border radius", () => cls.customBorderRadius, (v) => (cls.customBorderRadius = v || "0px"));
    field("Padding", () => cls.customPadding, (v) => (cls.customPadding = v || "0px"));
    field("Font size", () => cls.customFontSize, (v) => (cls.customFontSize = v || "inherit"));
  }

  private async persist(settings: ReturnType<PluginDataStore["getSettings"]>): Promise<void> {
    await this.dataStore.setSettings(settings);
    this.onChanged();
  }
}

```

## autoPair.test.ts

```typescript
import { describe, expect, it } from "vitest";
import { computeAutoPairEndSymbol } from "../src/core/autoPair";
import { FoldClass } from "../src/core/types";

function makeClass(overrides: Partial<FoldClass> = {}): FoldClass {
  return {
    id: "test",
    name: "Test",
    startSymbol: "[=",
    endSymbol: "=]",
    styleType: "pill",
    triggerText: "?",
    icon: "",
    useRegex: false,
    customTextColor: "",
    customBgColor: "",
    customBorderColor: "",
    customBorderStyle: "solid",
    customBorderWidth: "",
    customBorderRadius: "",
    customPadding: "",
    customFontSize: "",
    ...overrides,
  };
}

describe("computeAutoPairEndSymbol", () => {
  it("returns the end symbol once the start symbol has just been typed", () => {
    const result = computeAutoPairEndSymbol("hello [=", "", [makeClass()]);
    expect(result).toBe("=]");
  });

  it("returns null when the preceding text doesn't end with any start symbol", () => {
    const result = computeAutoPairEndSymbol("hello [", "", [makeClass()]);
    expect(result).toBeNull();
  });

  it("does not duplicate when the end symbol is already right there", () => {
    const result = computeAutoPairEndSymbol("[=", "=]", [makeClass()]);
    expect(result).toBeNull();
  });

  it("skips classes with identical start and end symbols (symmetric, ambiguous)", () => {
    const result = computeAutoPairEndSymbol("hello ==", "", [makeClass({ startSymbol: "==", endSymbol: "==" })]);
    expect(result).toBeNull();
  });

  it("checks classes in order and returns the first match", () => {
    const a = makeClass({ id: "a", startSymbol: "[[", endSymbol: "]]" });
    const b = makeClass({ id: "b", startSymbol: "[", endSymbol: "]" });
    const result = computeAutoPairEndSymbol("x [[", "", [a, b]);
    expect(result).toBe("]]");
  });

  it("handles multi-character symbols", () => {
    const cls = makeClass({ startSymbol: "{{", endSymbol: "}}" });
    expect(computeAutoPairEndSymbol("note {{", "", [cls])).toBe("}}");
    expect(computeAutoPairEndSymbol("note {", "", [cls])).toBeNull();
  });

  it("skips regex-delimiter classes — a pattern source isn't literal text to insert", () => {
    const cls = makeClass({ startSymbol: "\\[=+", endSymbol: "=+\\]", useRegex: true });
    const result = computeAutoPairEndSymbol("hello \\[=+", "", [cls]);
    expect(result).toBeNull();
  });
});

```

## delimiterValidation.test.ts

```typescript
import { describe, expect, it } from "vitest";
import { findDelimiterCollisions, findInvalidRegexClasses } from "../src/core/delimiterValidation";
import { FoldClass } from "../src/core/types";

function makeClass(overrides: Partial<FoldClass> = {}): FoldClass {
  return {
    id: "test",
    name: "Test",
    startSymbol: "[=",
    endSymbol: "=]",
    styleType: "pill",
    triggerText: "?",
    icon: "",
    useRegex: false,
    customTextColor: "",
    customBgColor: "",
    customBorderColor: "",
    customBorderStyle: "solid",
    customBorderWidth: "",
    customBorderRadius: "",
    customPadding: "",
    customFontSize: "",
    ...overrides,
  };
}

describe("findDelimiterCollisions", () => {
  it("reports no collisions for distinct, non-overlapping symbols", () => {
    const a = makeClass({ id: "a", startSymbol: "[=", endSymbol: "=]" });
    const b = makeClass({ id: "b", startSymbol: "{{", endSymbol: "}}" });
    expect(findDelimiterCollisions([a, b])).toHaveLength(0);
  });

  it("flags an exact duplicate start symbol on the later class", () => {
    const a = makeClass({ id: "a", name: "First", startSymbol: "[=" });
    const b = makeClass({ id: "b", name: "Second", startSymbol: "[=" });
    const collisions = findDelimiterCollisions([a, b]);
    expect(collisions).toHaveLength(1);
    expect(collisions[0]).toMatchObject({ classId: "b", shadowedByClassId: "a", reason: "duplicate" });
  });

  it("flags a later class whose start symbol is a prefix-extension of an earlier one", () => {
    const a = makeClass({ id: "a", name: "Short", startSymbol: "[" });
    const b = makeClass({ id: "b", name: "Long", startSymbol: "[[" });
    const collisions = findDelimiterCollisions([a, b]);
    expect(collisions).toHaveLength(1);
    expect(collisions[0]).toMatchObject({ classId: "b", shadowedByClassId: "a", reason: "prefix" });
  });

  it("does not flag when the shorter symbol comes after the longer one", () => {
    const a = makeClass({ id: "a", startSymbol: "[[" });
    const b = makeClass({ id: "b", startSymbol: "[" });
    // "[[".startsWith("[") is true, but here the SHORTER one is later —
    // it shadows the longer one which comes first, not the reverse, so
    // it's the longer (earlier) class that's actually fine; the shorter
    // (later) one is the one that would be shadowed going forward, which
    // isn't the case since it comes second and matches immediately.
    // Only the later class is ever checked against earlier ones.
    expect(findDelimiterCollisions([a, b])).toHaveLength(0);
  });

  it("ignores classes with an empty start symbol", () => {
    const a = makeClass({ id: "a", startSymbol: "" });
    const b = makeClass({ id: "b", startSymbol: "[=" });
    expect(findDelimiterCollisions([a, b])).toHaveLength(0);
  });

  it("does not compare regex-delimiter classes as if they were literal text", () => {
    const a = makeClass({ id: "a", startSymbol: "[", useRegex: false });
    const b = makeClass({ id: "b", startSymbol: "[", useRegex: true });
    // Same source string, but b is a regex class — comparing them as
    // literal prefixes wouldn't be meaningful, so this should not flag.
    expect(findDelimiterCollisions([a, b])).toHaveLength(0);
  });
});

describe("findInvalidRegexClasses", () => {
  it("reports nothing for a non-regex class regardless of its symbols", () => {
    const cls = makeClass({ startSymbol: "(unbalanced", useRegex: false });
    expect(findInvalidRegexClasses([cls])).toHaveLength(0);
  });

  it("reports nothing for valid regex delimiters", () => {
    const cls = makeClass({ startSymbol: "\\[=+", endSymbol: "=+\\]", useRegex: true });
    expect(findInvalidRegexClasses([cls])).toHaveLength(0);
  });

  it("flags an invalid start pattern", () => {
    const cls = makeClass({ startSymbol: "(unbalanced", endSymbol: "=]", useRegex: true });
    const issues = findInvalidRegexClasses([cls]);
    expect(issues).toHaveLength(1);
    expect(issues[0]).toMatchObject({ classId: "test", field: "start" });
  });

  it("flags both fields independently when both are invalid", () => {
    const cls = makeClass({ startSymbol: "(bad", endSymbol: "[bad", useRegex: true });
    const issues = findInvalidRegexClasses([cls]);
    expect(issues.map((i) => i.field).sort()).toEqual(["end", "start"]);
  });
});

```

## foldTree.test.ts

```typescript
import { describe, expect, it } from "vitest";
import { FoldParser } from "../src/core/parser";
import { assignFoldKeys, flattenFoldTree } from "../src/core/foldTree";
import { FoldClass } from "../src/core/types";

function makeClass(overrides: Partial<FoldClass> = {}): FoldClass {
  return {
    id: "test",
    name: "Test",
    startSymbol: "[=",
    endSymbol: "=]",
    styleType: "pill",
    triggerText: "?",
    icon: "",
    useRegex: false,
    customTextColor: "",
    customBgColor: "",
    customBorderColor: "",
    customBorderStyle: "solid",
    customBorderWidth: "",
    customBorderRadius: "",
    customPadding: "",
    customFontSize: "",
    ...overrides,
  };
}

describe("assignFoldKeys", () => {
  it("gives identical class+content folds the same base key on first occurrence", () => {
    const parser = new FoldParser([makeClass()]);
    const nodes = parser.parseLine("[=Paris=]", 0);
    const keys = assignFoldKeys(nodes);
    expect(keys.get(nodes[0])).toBe("test::Paris");
  });

  it("disambiguates duplicate class+content pairs by occurrence order", () => {
    const parser = new FoldParser([makeClass()]);
    const nodes = parser.parseLine("[=Paris=] ... [=Paris=]", 0);
    const keys = assignFoldKeys(nodes);
    expect(keys.get(nodes[0])).toBe("test::Paris");
    expect(keys.get(nodes[1])).toBe("test::Paris::1");
  });

  it("is stable across re-parses of unchanged text (survives reload/restart)", () => {
    const parser = new FoldParser([makeClass()]);
    const first = assignFoldKeys(parser.parseLine("[=Paris=] and [=Lyon=]", 0));
    const second = assignFoldKeys(parser.parseLine("[=Paris=] and [=Lyon=]", 0));
    expect([...first.values()]).toEqual([...second.values()]);
  });

  it("is unaffected by inserting an unrelated fold earlier in the line", () => {
    const parser = new FoldParser([makeClass()]);
    const before = assignFoldKeys(parser.parseLine("[=Paris=]", 0));
    const after = assignFoldKeys(parser.parseLine("[=Berlin=] [=Paris=]", 0));
    // content-based keys, unlike raw offsets, don't shift when something
    // is inserted earlier in the document
    const beforeNodes = parser.parseLine("[=Paris=]", 0);
    const afterNodes = parser.parseLine("[=Berlin=] [=Paris=]", 0);
    expect(before.get(beforeNodes[0])).toBe(after.get(afterNodes[1]));
  });

  it("assigns keys to nested children too", () => {
    const outer = makeClass({ id: "outer", startSymbol: "[[", endSymbol: "]]" });
    const inner = makeClass({ id: "inner" });
    const parser = new FoldParser([outer, inner]);
    const nodes = parser.parseLine("[[a [=b=]]]", 0);
    const keys = assignFoldKeys(nodes);
    expect(keys.get(nodes[0].children[0])).toBe("inner::b");
  });
});

describe("flattenFoldTree", () => {
  it("includes nested nodes at every depth", () => {
    const outer = makeClass({ id: "outer", startSymbol: "[[", endSymbol: "]]" });
    const inner = makeClass({ id: "inner" });
    const parser = new FoldParser([outer, inner]);
    const nodes = parser.parseLine("[[a [=b=] c]]", 0);
    const flat = flattenFoldTree(nodes);
    expect(flat.map((n) => n.classId)).toEqual(["outer", "inner"]);
  });
});

```

## inlineMarkdown.test.ts

```typescript
import { describe, expect, it } from "vitest";
import { InlineNode, parseInlineMarkdown } from "../src/core/inlineMarkdown";

describe("parseInlineMarkdown", () => {
  it("returns a single text node for plain text", () => {
    expect(parseInlineMarkdown("just plain text")).toEqual([{ type: "text", value: "just plain text" }]);
  });

  it("parses bold with **", () => {
    expect(parseInlineMarkdown("**bold**")).toEqual([{ type: "bold", children: [{ type: "text", value: "bold" }] }]);
  });

  it("parses bold with __", () => {
    expect(parseInlineMarkdown("__bold__")).toEqual([{ type: "bold", children: [{ type: "text", value: "bold" }] }]);
  });

  it("parses italic with single * and _", () => {
    expect(parseInlineMarkdown("*i*")).toEqual([{ type: "italic", children: [{ type: "text", value: "i" }] }]);
    expect(parseInlineMarkdown("_i_")).toEqual([{ type: "italic", children: [{ type: "text", value: "i" }] }]);
  });

  it("parses inline code", () => {
    expect(parseInlineMarkdown("`code`")).toEqual([{ type: "code", value: "code" }]);
  });

  it("does not interpret markdown inside code spans", () => {
    expect(parseInlineMarkdown("`**not bold**`")).toEqual([{ type: "code", value: "**not bold**" }]);
  });

  it("parses a markdown link", () => {
    expect(parseInlineMarkdown("[Anthropic](https://anthropic.com)")).toEqual([
      { type: "link", label: [{ type: "text", value: "Anthropic" }], url: "https://anthropic.com" },
    ]);
  });

  it("parses a wikilink without an alias", () => {
    expect(parseInlineMarkdown("[[Some Note]]")).toEqual([{ type: "wikilink", target: "Some Note" }]);
  });

  it("parses a wikilink with an alias", () => {
    expect(parseInlineMarkdown("[[Some Note|display text]]")).toEqual([
      { type: "wikilink", target: "Some Note", alias: "display text" },
    ]);
  });

  it("mixes plain text and formatting in sequence", () => {
    const result = parseInlineMarkdown("The capital is **Paris**, in `France`.");
    expect(result).toEqual([
      { type: "text", value: "The capital is " },
      { type: "bold", children: [{ type: "text", value: "Paris" }] },
      { type: "text", value: ", in " },
      { type: "code", value: "France" },
      { type: "text", value: "." },
    ]);
  });

  it("recurses into bold to find nested italic", () => {
    const result = parseInlineMarkdown("**bold *and italic* text**");
    expect(result).toEqual([
      {
        type: "bold",
        children: [
          { type: "text", value: "bold " },
          { type: "italic", children: [{ type: "text", value: "and italic" }] },
          { type: "text", value: " text" },
        ],
      },
    ]);
  });

  it("recurses into a link label for nested formatting", () => {
    const result = parseInlineMarkdown("[**bold link**](url)");
    expect(result).toEqual([
      {
        type: "link",
        label: [{ type: "bold", children: [{ type: "text", value: "bold link" }] }],
        url: "url",
      },
    ]);
  });

  it("treats an unclosed marker as literal text rather than throwing", () => {
    expect(() => parseInlineMarkdown("**never closed")).not.toThrow();
    const result = parseInlineMarkdown("**never closed");
    expect(result).toEqual([{ type: "text", value: "**never closed" }]);
  });

  it("degrades gracefully for a run of bare asterisks", () => {
    expect(() => parseInlineMarkdown("****")).not.toThrow();
    const result = parseInlineMarkdown("****") as InlineNode[];
    // every node collapses to plain text, no empty bold/italic nodes
    expect(result.every((n) => n.type === "text")).toBe(true);
    expect(result.map((n) => (n as { value: string }).value).join("")).toBe("****");
  });

  it("does not throw on an empty string", () => {
    expect(parseInlineMarkdown("")).toEqual([]);
  });

  it("does not treat an unmatched single bracket as a link", () => {
    expect(parseInlineMarkdown("[not a link")).toEqual([{ type: "text", value: "[not a link" }]);
  });
});

```

## parser.test.ts

```typescript
import { describe, expect, it } from "vitest";
import { FoldParser } from "../src/core/parser";
import { FoldClass } from "../src/core/types";

function makeClass(overrides: Partial<FoldClass> = {}): FoldClass {
  return {
    id: "test",
    name: "Test",
    startSymbol: "[=",
    endSymbol: "=]",
    styleType: "pill",
    triggerText: "?",
    icon: "",
    useRegex: false,
    customTextColor: "",
    customBgColor: "",
    customBorderColor: "",
    customBorderStyle: "solid",
    customBorderWidth: "",
    customBorderRadius: "",
    customPadding: "",
    customFontSize: "",
    ...overrides,
  };
}

describe("FoldParser", () => {
  it("parses a single fold with correct positions", () => {
    const parser = new FoldParser([makeClass()]);
    const [node] = parser.parseLine("The answer is [=Paris=].", 0);
    expect(node.content).toBe("Paris");
    expect(node.from).toBe(14);
    expect(node.to).toBe(23);
    expect(node.children).toHaveLength(0);
  });

  it("splits alias from content on |", () => {
    const parser = new FoldParser([makeClass()]);
    const [node] = parser.parseLine("[=Paris|France's capital=]", 0);
    expect(node.content).toBe("Paris");
    expect(node.alias).toBe("France's capital");
  });

  it("supports multiple non-overlapping folds on one line", () => {
    const parser = new FoldParser([makeClass()]);
    const nodes = parser.parseLine("[=a=] and [=b=]", 0);
    expect(nodes.map((n) => n.content)).toEqual(["a", "b"]);
  });

  it("builds a real tree for nested folds instead of discarding them", () => {
    const outer = makeClass({ id: "outer", startSymbol: "[[", endSymbol: "]]" });
    const inner = makeClass({ id: "inner", startSymbol: "[=", endSymbol: "=]" });
    const parser = new FoldParser([outer, inner]);

    const [node] = parser.parseLine("[[Paris is [=hint: capital=] of France]]", 0);
    expect(node.classId).toBe("outer");
    expect(node.children).toHaveLength(1);
    expect(node.children[0].classId).toBe("inner");
    expect(node.children[0].content).toBe("hint: capital");
    // The outer node's raw content still contains the nested delimiters verbatim.
    expect(node.content).toContain("[=hint: capital=]");
  });

  it("supports three levels of nesting", () => {
    const a = makeClass({ id: "a", startSymbol: "(", endSymbol: ")" });
    const b = makeClass({ id: "b", startSymbol: "[", endSymbol: "]" });
    const c = makeClass({ id: "c", startSymbol: "{", endSymbol: "}" });
    const parser = new FoldParser([a, b, c]);

    const [node] = parser.parseLine("(one [two {three}])", 0);
    expect(node.classId).toBe("a");
    expect(node.children[0].classId).toBe("b");
    expect(node.children[0].children[0].classId).toBe("c");
    expect(node.children[0].children[0].content).toBe("three");
  });

  it("closes only the innermost open fold on a matching end symbol", () => {
    const cls = makeClass();
    const parser = new FoldParser([cls]);
    const nodes = parser.parseLine("[=outer [=inner=] tail=]", 0);
    expect(nodes).toHaveLength(1);
    expect(nodes[0].children).toHaveLength(1);
    expect(nodes[0].children[0].content).toBe("inner");
  });

  it("leaves unterminated folds out of the result", () => {
    const parser = new FoldParser([makeClass()]);
    const nodes = parser.parseLine("this has [=no closing delimiter", 0);
    expect(nodes).toHaveLength(0);
  });

  it("ignores classes with an empty start symbol", () => {
    const parser = new FoldParser([makeClass({ startSymbol: "" })]);
    expect(() => parser.parseLine("anything", 0)).not.toThrow();
    expect(parser.parseLine("anything", 0)).toHaveLength(0);
  });

  it("treats an escaped pipe as literal content, not an alias separator", () => {
    const parser = new FoldParser([makeClass()]);
    const [node] = parser.parseLine("[=A \\| B=]", 0);
    expect(node.content).toBe("A | B");
    expect(node.alias).toBeUndefined();
  });

  it("still splits on a real, unescaped pipe after an escaped one", () => {
    const parser = new FoldParser([makeClass()]);
    const [node] = parser.parseLine("[=A \\| B|my alias=]", 0);
    expect(node.content).toBe("A | B");
    expect(node.alias).toBe("my alias");
  });

  it("records contentFrom as the absolute offset right after the start delimiter", () => {
    const parser = new FoldParser([makeClass()]);
    const [node] = parser.parseLine("hi [=Paris=]", 0);
    // "hi [=" is 5 chars, so content starts at offset 5
    expect(node.contentFrom).toBe(5);
    expect(node.content).toBe("Paris");
  });
});

describe("FoldParser regex delimiters", () => {
  it("matches a regex start/end pair instead of literal text", () => {
    const cls = makeClass({ startSymbol: "\\[=+", endSymbol: "=+\\]", useRegex: true });
    const parser = new FoldParser([cls]);
    const [node] = parser.parseLine("[===Paris===]", 0);
    expect(node.content).toBe("Paris");
  });

  it("computes contentFrom correctly when the matched length differs from the pattern source length", () => {
    // source "-+" is 2 chars, but greedily matches all 5 consecutive
    // dashes — proves contentFrom comes from the actual match, not
    // startSymbol.length (which would be wrong here: 2, not 5)
    const cls = makeClass({ startSymbol: "-+", endSymbol: "-+", useRegex: true });
    const parser = new FoldParser([cls]);
    const [node] = parser.parseLine("-----Paris-----", 0);
    expect(node.content).toBe("Paris");
    expect(node.contentFrom).toBe(5);
    expect(node.from).toBe(0);
    expect(node.to).toBe(15);
  });

  it("falls back to no match (not a crash) for an invalid regex", () => {
    const cls = makeClass({ startSymbol: "(unterminated", endSymbol: "=]", useRegex: true });
    const parser = new FoldParser([cls]);
    expect(() => parser.parseLine("(unterminated foo=]", 0)).not.toThrow();
    expect(parser.parseLine("(unterminated foo=]", 0)).toHaveLength(0);
  });

  it("does not infinite-loop on a zero-width-matching start pattern", () => {
    const cls = makeClass({ startSymbol: "x*", endSymbol: "=]", useRegex: true });
    const parser = new FoldParser([cls]);
    expect(() => parser.parseLine("some plain text=]", 0)).not.toThrow();
  });

  it("supports nesting with regex classes just like literal ones", () => {
    const outer = makeClass({ id: "outer", startSymbol: "\\(+", endSymbol: "\\)+", useRegex: true });
    const inner = makeClass({ id: "inner" });
    const parser = new FoldParser([outer, inner]);
    const [node] = parser.parseLine("((a [=b=] c))", 0);
    expect(node.classId).toBe("outer");
    expect(node.children[0].classId).toBe("inner");
    expect(node.children[0].content).toBe("b");
  });
});

```

## esbuild.config.mjs

```javascript
import esbuild from "esbuild";
import process from "process";
import builtins from "builtin-modules";

const banner = `/*
THIS IS A GENERATED/BUNDLED FILE BY ESBUILD
if you want to view the source code, please visit the source repository.
*/`;

const prod = process.argv[2] === "production";

const context = await esbuild.context({
  banner: { js: banner },
  entryPoints: ["src/main.ts"],
  bundle: true,
  external: [
    "obsidian",
    "electron",
    "@codemirror/autocomplete",
    "@codemirror/collab",
    "@codemirror/commands",
    "@codemirror/language",
    "@codemirror/lint",
    "@codemirror/search",
    "@codemirror/state",
    "@codemirror/view",
    "@lezer/common",
    "@lezer/highlight",
    "@lezer/lr",
    ...builtins,
  ],
  format: "cjs",
  target: "es2020",
  logLevel: "info",
  sourcemap: prod ? false : "inline",
  outfile: "main.js",
  minify: prod,
});

if (prod) {
  await context.rebuild();
  process.exit(0);
} else {
  await context.watch();
}

```

## manifest.json

```json
{
  "id": "inline-fold",
  "name": "Inline Fold",
  "version": "2.0.0",
  "minAppVersion": "1.5.0",
  "description": "Encapsulates inline text details seamlessly behind an expandable trigger.",
  "author": "Mohamed Saleh",
  "isDesktopOnly": false
}

```

## package.json

```json
{
  "name": "inline-fold",
  "version": "2.0.0",
  "description": "Encapsulates inline text details seamlessly behind an expandable trigger.",
  "main": "main.js",
  "scripts": {
    "dev": "node esbuild.config.mjs",
    "build": "tsc -noEmit -skipLibCheck && node esbuild.config.mjs production",
    "typecheck": "tsc -noEmit -skipLibCheck",
    "test": "vitest run"
  },
  "keywords": [],
  "author": "",
  "license": "MIT",
  "devDependencies": {
    "@codemirror/state": "^6.4.1",
    "@codemirror/view": "^6.26.3",
    "@types/node": "^20.12.7",
    "builtin-modules": "^3.3.0",
    "esbuild": "^0.20.2",
    "obsidian": "^1.5.7",
    "tslib": "2.6.2",
    "typescript": "^5.4.5",
    "vitest": "^1.5.0"
  }
}

```

## package-lock.json

```json
{
  "name": "inline-fold",
  "version": "2.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "inline-fold",
      "version": "2.0.0",
      "license": "MIT",
      "devDependencies": {
        "@codemirror/state": "^6.4.1",
        "@codemirror/view": "^6.26.3",
        "@types/node": "^20.12.7",
        "builtin-modules": "^3.3.0",
        "esbuild": "^0.20.2",
        "obsidian": "^1.5.7",
        "tslib": "2.6.2",
        "typescript": "^5.4.5",
        "vitest": "^1.5.0"
      }
    },
    "node_modules/@codemirror/state": {
      "version": "6.7.1",
      "resolved": "https://registry.npmjs.org/@codemirror/state/-/state-6.7.1.tgz",
      "integrity": "sha512-9QzNDgE4EYDnAHfrTlR2lwiPciiOymLtwKK+8yHQzCc7GXhAP9xdEbEJFy2IWB1j9UGUl9BsgMmTo/ImA02T7A==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@marijn/find-cluster-break": "^1.0.0"
      }
    },
    "node_modules/@codemirror/view": {
      "version": "6.43.9",
      "resolved": "https://registry.npmjs.org/@codemirror/view/-/view-6.43.9.tgz",
      "integrity": "sha512-sTuUzTpPMFebRhg6dawChoKKgndIwfjmJgKVxBefPElcU2NwQ6AFroupk0SFqEerQyZOGRfDNnSN8Dw/lMAsXw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@codemirror/state": "^6.7.0",
        "crelt": "^1.0.6",
        "style-mod": "^4.1.0",
        "w3c-keyname": "^2.2.4"
      }
    },
    "node_modules/@esbuild/aix-ppc64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/aix-ppc64/-/aix-ppc64-0.20.2.tgz",
      "integrity": "sha512-D+EBOJHXdNZcLJRBkhENNG8Wji2kgc9AZ9KiPr1JuZjsNtyHzrsfLRrY0tk2H2aoFu6RANO1y1iPPUCDYWkb5g==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "aix"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/android-arm": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/android-arm/-/android-arm-0.20.2.tgz",
      "integrity": "sha512-t98Ra6pw2VaDhqNWO2Oph2LXbz/EJcnLmKLGBJwEwXX/JAN83Fym1rU8l0JUWK6HkIbWONCSSatf4sf2NBRx/w==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/android-arm64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/android-arm64/-/android-arm64-0.20.2.tgz",
      "integrity": "sha512-mRzjLacRtl/tWU0SvD8lUEwb61yP9cqQo6noDZP/O8VkwafSYwZ4yWy24kan8jE/IMERpYncRt2dw438LP3Xmg==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/android-x64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/android-x64/-/android-x64-0.20.2.tgz",
      "integrity": "sha512-btzExgV+/lMGDDa194CcUQm53ncxzeBrWJcncOBxuC6ndBkKxnHdFJn86mCIgTELsooUmwUm9FkhSp5HYu00Rg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/darwin-arm64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/darwin-arm64/-/darwin-arm64-0.20.2.tgz",
      "integrity": "sha512-4J6IRT+10J3aJH3l1yzEg9y3wkTDgDk7TSDFX+wKFiWjqWp/iCfLIYzGyasx9l0SAFPT1HwSCR+0w/h1ES/MjA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/darwin-x64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/darwin-x64/-/darwin-x64-0.20.2.tgz",
      "integrity": "sha512-tBcXp9KNphnNH0dfhv8KYkZhjc+H3XBkF5DKtswJblV7KlT9EI2+jeA8DgBjp908WEuYll6pF+UStUCfEpdysA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/freebsd-arm64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/freebsd-arm64/-/freebsd-arm64-0.20.2.tgz",
      "integrity": "sha512-d3qI41G4SuLiCGCFGUrKsSeTXyWG6yem1KcGZVS+3FYlYhtNoNgYrWcvkOoaqMhwXSMrZRl69ArHsGJ9mYdbbw==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/freebsd-x64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/freebsd-x64/-/freebsd-x64-0.20.2.tgz",
      "integrity": "sha512-d+DipyvHRuqEeM5zDivKV1KuXn9WeRX6vqSqIDgwIfPQtwMP4jaDsQsDncjTDDsExT4lR/91OLjRo8bmC1e+Cw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-arm": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-arm/-/linux-arm-0.20.2.tgz",
      "integrity": "sha512-VhLPeR8HTMPccbuWWcEUD1Az68TqaTYyj6nfE4QByZIQEQVWBB8vup8PpR7y1QHL3CpcF6xd5WVBU/+SBEvGTg==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-arm64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-arm64/-/linux-arm64-0.20.2.tgz",
      "integrity": "sha512-9pb6rBjGvTFNira2FLIWqDk/uaf42sSyLE8j1rnUpuzsODBq7FvpwHYZxQ/It/8b+QOS1RYfqgGFNLRI+qlq2A==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-ia32": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-ia32/-/linux-ia32-0.20.2.tgz",
      "integrity": "sha512-o10utieEkNPFDZFQm9CoP7Tvb33UutoJqg3qKf1PWVeeJhJw0Q347PxMvBgVVFgouYLGIhFYG0UGdBumROyiig==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-loong64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-loong64/-/linux-loong64-0.20.2.tgz",
      "integrity": "sha512-PR7sp6R/UC4CFVomVINKJ80pMFlfDfMQMYynX7t1tNTeivQ6XdX5r2XovMmha/VjR1YN/HgHWsVcTRIMkymrgQ==",
      "cpu": [
        "loong64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-mips64el": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-mips64el/-/linux-mips64el-0.20.2.tgz",
      "integrity": "sha512-4BlTqeutE/KnOiTG5Y6Sb/Hw6hsBOZapOVF6njAESHInhlQAghVVZL1ZpIctBOoTFbQyGW+LsVYZ8lSSB3wkjA==",
      "cpu": [
        "mips64el"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-ppc64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-ppc64/-/linux-ppc64-0.20.2.tgz",
      "integrity": "sha512-rD3KsaDprDcfajSKdn25ooz5J5/fWBylaaXkuotBDGnMnDP1Uv5DLAN/45qfnf3JDYyJv/ytGHQaziHUdyzaAg==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-riscv64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-riscv64/-/linux-riscv64-0.20.2.tgz",
      "integrity": "sha512-snwmBKacKmwTMmhLlz/3aH1Q9T8v45bKYGE3j26TsaOVtjIag4wLfWSiZykXzXuE1kbCE+zJRmwp+ZbIHinnVg==",
      "cpu": [
        "riscv64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-s390x": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-s390x/-/linux-s390x-0.20.2.tgz",
      "integrity": "sha512-wcWISOobRWNm3cezm5HOZcYz1sKoHLd8VL1dl309DiixxVFoFe/o8HnwuIwn6sXre88Nwj+VwZUvJf4AFxkyrQ==",
      "cpu": [
        "s390x"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-x64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-x64/-/linux-x64-0.20.2.tgz",
      "integrity": "sha512-1MdwI6OOTsfQfek8sLwgyjOXAu+wKhLEoaOLTjbijk6E2WONYpH9ZU2mNtR+lZ2B4uwr+usqGuVfFT9tMtGvGw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/netbsd-x64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/netbsd-x64/-/netbsd-x64-0.20.2.tgz",
      "integrity": "sha512-K8/DhBxcVQkzYc43yJXDSyjlFeHQJBiowJ0uVL6Tor3jGQfSGHNNJcWxNbOI8v5k82prYqzPuwkzHt3J1T1iZQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "netbsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/openbsd-x64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/openbsd-x64/-/openbsd-x64-0.20.2.tgz",
      "integrity": "sha512-eMpKlV0SThJmmJgiVyN9jTPJ2VBPquf6Kt/nAoo6DgHAoN57K15ZghiHaMvqjCye/uU4X5u3YSMgVBI1h3vKrQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openbsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/sunos-x64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/sunos-x64/-/sunos-x64-0.20.2.tgz",
      "integrity": "sha512-2UyFtRC6cXLyejf/YEld4Hajo7UHILetzE1vsRcGL3earZEW77JxrFjH4Ez2qaTiEfMgAXxfAZCm1fvM/G/o8w==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "sunos"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/win32-arm64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-arm64/-/win32-arm64-0.20.2.tgz",
      "integrity": "sha512-GRibxoawM9ZCnDxnP3usoUDO9vUkpAxIIZ6GQI+IlVmr5kP3zUq+l17xELTHMWTWzjxa2guPNyrpq1GWmPvcGQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/win32-ia32": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-ia32/-/win32-ia32-0.20.2.tgz",
      "integrity": "sha512-HfLOfn9YWmkSKRQqovpnITazdtquEW8/SoHW7pWpuEeguaZI4QnCRW6b+oZTztdBnZOS2hqJ6im/D5cPzBTTlQ==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/win32-x64": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-x64/-/win32-x64-0.20.2.tgz",
      "integrity": "sha512-N49X4lJX27+l9jbLKSqZ6bKNjzQvHaT8IIFUy+YIqmXQdjYCToGWwOItDrfby14c78aDd5NHQl29xingXfCdLQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@jest/schemas": {
      "version": "29.6.3",
      "resolved": "https://registry.npmjs.org/@jest/schemas/-/schemas-29.6.3.tgz",
      "integrity": "sha512-mo5j5X+jIZmJQveBKeS/clAueipV7KgiX1vMgCxam1RNYiqE1w62n0/tJJnHtjW8ZHcQco5gY85jA3mi0L+nSA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@sinclair/typebox": "^0.27.8"
      },
      "engines": {
        "node": "^14.15.0 || ^16.10.0 || >=18.0.0"
      }
    },
    "node_modules/@jridgewell/sourcemap-codec": {
      "version": "1.6.0",
      "resolved": "https://registry.npmjs.org/@jridgewell/sourcemap-codec/-/sourcemap-codec-1.6.0.tgz",
      "integrity": "sha512-T7jf+5zgsZHwNJ4lvQ7/aezbyk0nNX+zJVWpmHA7VYsEx7a7qr5Rg5IbtJFqkgze5Y2sruq1RUY8Q837Od7iFw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@marijn/find-cluster-break": {
      "version": "1.0.4",
      "resolved": "https://registry.npmjs.org/@marijn/find-cluster-break/-/find-cluster-break-1.0.4.tgz",
      "integrity": "sha512-Wy0V7+SGUjnF9/TkiM1hKVDPj7jKXduPNboMVtHTA8dySMURWqfg/JZ9E2Sq8JgSJmkl7k7Qe9FLeMSrSraWmQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@napi-rs/lzma-linux-x64-gnu": {
      "version": "1.5.1",
      "resolved": "https://registry.npmjs.org/@napi-rs/lzma-linux-x64-gnu/-/lzma-linux-x64-gnu-1.5.1.tgz",
      "integrity": "sha512-oTXEIha4SsuXdTA4Iyskj0kpdx2yVXdhd75c2v3xGrHFfVMsbhTPZU/nMPL4sWKo4pBHm3aucLaqGlF696dTyQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": "^22.20 || ^24.12 || >=25"
      }
    },
    "node_modules/@rollup/rollup-android-arm-eabi": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-android-arm-eabi/-/rollup-android-arm-eabi-4.63.0.tgz",
      "integrity": "sha512-70TeIFezKKy65LgAVyQh+w94/gjWhvPWaLaGGeMEgVrPkQhuj/M5bAYYZzIFUj9Y69oHyTm5Um/R6gcLh4A8JA==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ]
    },
    "node_modules/@rollup/rollup-android-arm64": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-android-arm64/-/rollup-android-arm64-4.63.0.tgz",
      "integrity": "sha512-YC86tYIHK6M1IV+wbzO+Bxk8RCBr6ZyWYgWxUCzaZD8mc8rrFoIJDNzDrkHBYRc/wKdrsIXmm6/F7NzrAO+OrA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ]
    },
    "node_modules/@rollup/rollup-darwin-arm64": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-darwin-arm64/-/rollup-darwin-arm64-4.63.0.tgz",
      "integrity": "sha512-oI+ECtUcli0y0fi4xpW82GdPIXdTkI8G8DSjG2LRuw09fPAGykaWYH/hXxiKuTxiAjiPSTIIuYUqof5Z2hShWw==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ]
    },
    "node_modules/@rollup/rollup-darwin-x64": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-darwin-x64/-/rollup-darwin-x64-4.63.0.tgz",
      "integrity": "sha512-NwV+1s7TiKrMe4owHyKB/dTLD7ZJD0YEBEhIz+hvav1Cu1GReJjF+rsdNwjzENQeIAbE/CoNiaAc5Vz2h5DPAA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ]
    },
    "node_modules/@rollup/rollup-freebsd-arm64": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-freebsd-arm64/-/rollup-freebsd-arm64-4.63.0.tgz",
      "integrity": "sha512-tWtHBTu5gOPK4u4Urtk4qAHW3zZ9rQAmbssO8gp7ELvGTGI3aCiq6NqyTQ0PCIg7KbHJF2UkGDDs77YZGxfjCA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ]
    },
    "node_modules/@rollup/rollup-freebsd-x64": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-freebsd-x64/-/rollup-freebsd-x64-4.63.0.tgz",
      "integrity": "sha512-2qPoJiwTvtHQ27NnYvTnsgk8laXWYuVmNESG8WFZBcEPKLfZ3I27qBJarjVRQtwGeYyRfq5ZowHXih9lm2BItw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm-gnueabihf": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm-gnueabihf/-/rollup-linux-arm-gnueabihf-4.63.0.tgz",
      "integrity": "sha512-FQwsTRvLNuHoTdICABJQfbPUSEueISGmnpT06tXTMpfprf5NiKLSXKA0A+w45wJnCmZAnzgqBwbt6ARFuyOi5w==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm-musleabihf": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm-musleabihf/-/rollup-linux-arm-musleabihf-4.63.0.tgz",
      "integrity": "sha512-BBVTXziw8mY1a4ZbWME9tZyfzqXCDPqaC7Z3heQ29p5dkvXzwL0NwelO8zLa8c3RBKvl3YTuSnBgsBhYBtwjIw==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm64-gnu": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm64-gnu/-/rollup-linux-arm64-gnu-4.63.0.tgz",
      "integrity": "sha512-w2Iyy9+RqKwx3d9qWMKsJg0FfRBsY0/pXNv0mCQ3ueRvJI6+QAScfD4nrMlzFLs2HNVW6Ew+mtZfDl9b7Ew5/Q==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm64-musl": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm64-musl/-/rollup-linux-arm64-musl-4.63.0.tgz",
      "integrity": "sha512-YK++KtrFRHYE0P6/RtYEAy9t8F37znP+K03RrIuLPYOL6SVlObRumf/0OE4V/h63xL9DwkWbNssZfmA9hawuDA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-loong64-gnu": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-loong64-gnu/-/rollup-linux-loong64-gnu-4.63.0.tgz",
      "integrity": "sha512-aBfOG6fP7YkkPmTqPwufRJeFyz7WPpECv9XNbnsk9+vg7rxdih0lbtEel7jcRng4LZrrmU3FfitCFyEj4BWDWg==",
      "cpu": [
        "loong64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-loong64-musl": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-loong64-musl/-/rollup-linux-loong64-musl-4.63.0.tgz",
      "integrity": "sha512-LGaHEOeHNAag9VuS1Crs5DFg4RrU9MPi2nVnNJk9DTePx/B6RRYKVmrIXt2h7YOJlwjaFJ6lwtFDliZxScTLrQ==",
      "cpu": [
        "loong64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-ppc64-gnu": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-ppc64-gnu/-/rollup-linux-ppc64-gnu-4.63.0.tgz",
      "integrity": "sha512-jClvk+J0FC3b7Udvegiw5/4hErbHtmsNsQgENnKXDWtNCJXsJYZH5WURvu7imDOO38xYml24eeh5x3A04ppwCw==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-ppc64-musl": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-ppc64-musl/-/rollup-linux-ppc64-musl-4.63.0.tgz",
      "integrity": "sha512-0OJlaGK+8+B777Ql5okIpD7ua5Ro9+VB9Ve0OKa28OQJZ1RbuUBVNHK/e3pr4BROqsyPl1JrPO1ZxJseCNffcA==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-riscv64-gnu": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-riscv64-gnu/-/rollup-linux-riscv64-gnu-4.63.0.tgz",
      "integrity": "sha512-Ygsx+HoNH7afwi1bTIXbnTvVnsO+zurPLSYxybV1hHFVU72OWOCl6v05ql/z0hkpAPx+DK7Kn9Bi7MayCcjLTA==",
      "cpu": [
        "riscv64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-riscv64-musl": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-riscv64-musl/-/rollup-linux-riscv64-musl-4.63.0.tgz",
      "integrity": "sha512-pDQxtMGb+OvG3fLwR2OkZlSd47hW+kWg4BYMG/++sR6RqorQccwPTDsxda5hPwiIeIErAnCF9ma3SAU06bdQtQ==",
      "cpu": [
        "riscv64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-s390x-gnu": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-s390x-gnu/-/rollup-linux-s390x-gnu-4.63.0.tgz",
      "integrity": "sha512-0BnUG9mS8I4SSHr3XsxVhuCMEiu+rX61xxZF5vujso4LaiAGFZFxvDjg6Xn6tLPNTUAfuCvQYas4LMQMVsKRSQ==",
      "cpu": [
        "s390x"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-x64-gnu": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-x64-gnu/-/rollup-linux-x64-gnu-4.63.0.tgz",
      "integrity": "sha512-Adu/VttB1dpPNW+FEacrZ+xVm9tFty84+RrFzsqlFaPxoJB+9XXyDGtp5dCOoBwGBIEVH0To7lExFXEx0BIF4A==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-x64-musl": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-x64-musl/-/rollup-linux-x64-musl-4.63.0.tgz",
      "integrity": "sha512-NQ3bDvjUbFKmP23671xUlXtKmqVsUBd6M4PQCvbmNtOy06hnQIdKHy8oG/6S3R/S6He1JgPk6A5VT+prAJMYEw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-openbsd-x64": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-openbsd-x64/-/rollup-openbsd-x64-4.63.0.tgz",
      "integrity": "sha512-u2eDAl4+0aFvA13GxlGBtTI3SS3sdgwgtV0HyjZ0QaQVCgNE+jqNGey+GtxWiq+wxr/UycAx/OnfJzApCFamvA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openbsd"
      ]
    },
    "node_modules/@rollup/rollup-openharmony-arm64": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-openharmony-arm64/-/rollup-openharmony-arm64-4.63.0.tgz",
      "integrity": "sha512-XvRb5vfW3wAZQ+ZUG21AnHHDKtNcw99eigzEhjr//NZ3u7SoBaPP0seSc7FgP7p1epAEdAoZckMW9WY/+4w70w==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openharmony"
      ]
    },
    "node_modules/@rollup/rollup-win32-arm64-msvc": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-arm64-msvc/-/rollup-win32-arm64-msvc-4.63.0.tgz",
      "integrity": "sha512-iZPmniy4kNBf5yo2RezbkYNNK5HPbXE9+g+twnbqSng7dtLEJy1SKoxiE/ni4FDacjyuZpEeb9U054N4EoKHYw==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@rollup/rollup-win32-ia32-msvc": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-ia32-msvc/-/rollup-win32-ia32-msvc-4.63.0.tgz",
      "integrity": "sha512-mFBBd+LF37fnE8JnYUOH+imj0aPFPK30vpar4ehJkgnLj9sZn8ZxiRENmLtgIwxK7TC8klF6N57fxdNBwQoqOA==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@rollup/rollup-win32-x64-gnu": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-x64-gnu/-/rollup-win32-x64-gnu-4.63.0.tgz",
      "integrity": "sha512-ujeqEY3B+zbGn3Z4Q03cUBG/LGWnBJncVT36WER31LcOsQk9+1dmINKKtvmmfChUvRbK1G0R8OhMWFgHgaZtAw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@rollup/rollup-win32-x64-msvc": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-x64-msvc/-/rollup-win32-x64-msvc-4.63.0.tgz",
      "integrity": "sha512-hncn90N4sOky0L2LKE5oESKLbxCPeVo4eLA2LSMoDzM+879ml4WSr+Rr4DWknNIVVvS1Hirkc9hx02W6YxS8rQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@sinclair/typebox": {
      "version": "0.27.12",
      "resolved": "https://registry.npmjs.org/@sinclair/typebox/-/typebox-0.27.12.tgz",
      "integrity": "sha512-hhyNJ+nbR6ZR7pToHvllEFun9TL0sbL+tk/ON75lo+Xas054uez98qRbsuNt7MBCyZKK4+8Yli/OAGZhmfBZ/g==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@types/codemirror": {
      "version": "5.60.8",
      "resolved": "https://registry.npmjs.org/@types/codemirror/-/codemirror-5.60.8.tgz",
      "integrity": "sha512-VjFgDF/eB+Aklcy15TtOTLQeMjTo07k7KAjql8OK5Dirr7a6sJY4T1uVBDuTVG9VEmn1uUsohOpYnVfgC6/jyw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/tern": "*"
      }
    },
    "node_modules/@types/estree": {
      "version": "1.0.9",
      "resolved": "https://registry.npmjs.org/@types/estree/-/estree-1.0.9.tgz",
      "integrity": "sha512-GhdPgy1el4/ImP05X05Uw4cw2/M93BCUmnEvWZNStlCzEKME4Fkk+YpoA5OiHNQmoS7Cafb8Xa3Pya8m1Qrzeg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@types/node": {
      "version": "20.19.43",
      "resolved": "https://registry.npmjs.org/@types/node/-/node-20.19.43.tgz",
      "integrity": "sha512-6oYBAi5ikg4Pl+kGsoYtawUMBT2zZMCvPNF7pVLnHZfd1zf38DRiWn/gT01RYCdUqkv7Fhr+C9ot4/tb+2sVvA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "undici-types": "~6.21.0"
      }
    },
    "node_modules/@types/tern": {
      "version": "0.23.9",
      "resolved": "https://registry.npmjs.org/@types/tern/-/tern-0.23.9.tgz",
      "integrity": "sha512-ypzHFE/wBzh+BlH6rrBgS5I/Z7RD21pGhZ2rltb/+ZrVM1awdZwjx7hE5XfuYgHWk9uvV5HLZN3SloevCAp3Bw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/estree": "*"
      }
    },
    "node_modules/@vitest/expect": {
      "version": "1.6.1",
      "resolved": "https://registry.npmjs.org/@vitest/expect/-/expect-1.6.1.tgz",
      "integrity": "sha512-jXL+9+ZNIJKruofqXuuTClf44eSpcHlgj3CiuNihUF3Ioujtmc0zIa3UJOW5RjDK1YLBJZnWBlPuqhYycLioog==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@vitest/spy": "1.6.1",
        "@vitest/utils": "1.6.1",
        "chai": "^4.3.10"
      },
      "funding": {
        "url": "https://opencollective.com/vitest"
      }
    },
    "node_modules/@vitest/runner": {
      "version": "1.6.1",
      "resolved": "https://registry.npmjs.org/@vitest/runner/-/runner-1.6.1.tgz",
      "integrity": "sha512-3nSnYXkVkf3mXFfE7vVyPmi3Sazhb/2cfZGGs0JRzFsPFvAMBEcrweV1V1GsrstdXeKCTXlJbvnQwGWgEIHmOA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@vitest/utils": "1.6.1",
        "p-limit": "^5.0.0",
        "pathe": "^1.1.1"
      },
      "funding": {
        "url": "https://opencollective.com/vitest"
      }
    },
    "node_modules/@vitest/snapshot": {
      "version": "1.6.1",
      "resolved": "https://registry.npmjs.org/@vitest/snapshot/-/snapshot-1.6.1.tgz",
      "integrity": "sha512-WvidQuWAzU2p95u8GAKlRMqMyN1yOJkGHnx3M1PL9Raf7AQ1kwLKg04ADlCa3+OXUZE7BceOhVZiuWAbzCKcUQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "magic-string": "^0.30.5",
        "pathe": "^1.1.1",
        "pretty-format": "^29.7.0"
      },
      "funding": {
        "url": "https://opencollective.com/vitest"
      }
    },
    "node_modules/@vitest/spy": {
      "version": "1.6.1",
      "resolved": "https://registry.npmjs.org/@vitest/spy/-/spy-1.6.1.tgz",
      "integrity": "sha512-MGcMmpGkZebsMZhbQKkAf9CX5zGvjkBTqf8Zx3ApYWXr3wG+QvEu2eXWfnIIWYSJExIp4V9FCKDEeygzkYrXMw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "tinyspy": "^2.2.0"
      },
      "funding": {
        "url": "https://opencollective.com/vitest"
      }
    },
    "node_modules/@vitest/utils": {
      "version": "1.6.1",
      "resolved": "https://registry.npmjs.org/@vitest/utils/-/utils-1.6.1.tgz",
      "integrity": "sha512-jOrrUvXM4Av9ZWiG1EajNto0u96kWAhJ1LmPmJhXXQx/32MecEKd10pOLYgS2BQx1TgkGhloPU1ArDW2vvaY6g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "diff-sequences": "^29.6.3",
        "estree-walker": "^3.0.3",
        "loupe": "^2.3.7",
        "pretty-format": "^29.7.0"
      },
      "funding": {
        "url": "https://opencollective.com/vitest"
      }
    },
    "node_modules/acorn": {
      "version": "8.18.0",
      "resolved": "https://registry.npmjs.org/acorn/-/acorn-8.18.0.tgz",
      "integrity": "sha512-lGq+9yr1/GuAWaVYIHRjvvySG5/4VfKIvC8EWxStPdcDh/Ka7FG3twP6v4d5BkravUilhIAsG4Qj83t02LWUPQ==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "acorn": "bin/acorn"
      },
      "engines": {
        "node": ">=0.4.0"
      }
    },
    "node_modules/acorn-walk": {
      "version": "8.3.5",
      "resolved": "https://registry.npmjs.org/acorn-walk/-/acorn-walk-8.3.5.tgz",
      "integrity": "sha512-HEHNfbars9v4pgpW6SO1KSPkfoS0xVOM/9UzkJltjlsHZmJasxg8aXkuZa7SMf8vKGIBhpUsPluQSqhJFCqebw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "acorn": "^8.11.0"
      },
      "engines": {
        "node": ">=0.4.0"
      }
    },
    "node_modules/ansi-styles": {
      "version": "5.2.0",
      "resolved": "https://registry.npmjs.org/ansi-styles/-/ansi-styles-5.2.0.tgz",
      "integrity": "sha512-Cxwpt2SfTzTtXcfOlzGEee8O+c+MmUgGrNiBcXnuWxuFJHe6a5Hz7qwhwe5OgaSYI0IJvkLqWX1ASG+cJOkEiA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/chalk/ansi-styles?sponsor=1"
      }
    },
    "node_modules/assertion-error": {
      "version": "1.1.0",
      "resolved": "https://registry.npmjs.org/assertion-error/-/assertion-error-1.1.0.tgz",
      "integrity": "sha512-jgsaNduz+ndvGyFt3uSuWqvy4lCnIJiovtouQN5JZHOKCS2QuhEdbcQHFhVksz2N2U9hXJo8odG7ETyWlEeuDw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": "*"
      }
    },
    "node_modules/builtin-modules": {
      "version": "3.3.0",
      "resolved": "https://registry.npmjs.org/builtin-modules/-/builtin-modules-3.3.0.tgz",
      "integrity": "sha512-zhaCDicdLuWN5UbN5IMnFqNMhNfo919sH85y2/ea+5Yg9TsTkeZxpL+JLbp6cgYFS4sRLp3YV4S6yDuqVWHYOw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/cac": {
      "version": "6.7.14",
      "resolved": "https://registry.npmjs.org/cac/-/cac-6.7.14.tgz",
      "integrity": "sha512-b6Ilus+c3RrdDk+JhLKUAQfzzgLEPy6wcXqS7f/xe1EETvsDP6GORG7SFuOs6cID5YkqchW/LXZbX5bc8j7ZcQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/chai": {
      "version": "4.5.0",
      "resolved": "https://registry.npmjs.org/chai/-/chai-4.5.0.tgz",
      "integrity": "sha512-RITGBfijLkBddZvnn8jdqoTypxvqbOLYQkGGxXzeFjVHvudaPw0HNFD9x928/eUwYWd2dPCugVqspGALTZZQKw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "assertion-error": "^1.1.0",
        "check-error": "^1.0.3",
        "deep-eql": "^4.1.3",
        "get-func-name": "^2.0.2",
        "loupe": "^2.3.6",
        "pathval": "^1.1.1",
        "type-detect": "^4.1.0"
      },
      "engines": {
        "node": ">=4"
      }
    },
    "node_modules/check-error": {
      "version": "1.0.3",
      "resolved": "https://registry.npmjs.org/check-error/-/check-error-1.0.3.tgz",
      "integrity": "sha512-iKEoDYaRmd1mxM90a2OEfWhjsjPpYPuQ+lMYsoxB126+t8fw7ySEO48nmDg5COTjxDI65/Y2OWpeEHk3ZOe8zg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "get-func-name": "^2.0.2"
      },
      "engines": {
        "node": "*"
      }
    },
    "node_modules/confbox": {
      "version": "0.1.8",
      "resolved": "https://registry.npmjs.org/confbox/-/confbox-0.1.8.tgz",
      "integrity": "sha512-RMtmw0iFkeR4YV+fUOSucriAQNb9g8zFR52MWCtl+cCZOFRNL6zeB395vPzFhEjjn4fMxXudmELnl/KF/WrK6w==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/crelt": {
      "version": "1.0.7",
      "resolved": "https://registry.npmjs.org/crelt/-/crelt-1.0.7.tgz",
      "integrity": "sha512-aK6BbWfhf4U/wCcLHKPJl/xa6VkVstRaPywWtMKGwuOLc/wZTyQYuoxgvZnNsBvv7Kg3YTBQYYBCggcviQczuA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/cross-spawn": {
      "version": "7.0.6",
      "resolved": "https://registry.npmjs.org/cross-spawn/-/cross-spawn-7.0.6.tgz",
      "integrity": "sha512-uV2QOWP2nWzsy2aMp8aRibhi9dlzF5Hgh5SHaB9OiTGEyDTiJJyx0uy51QXdyWbtAHNua4XJzUKca3OzKUd3vA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "path-key": "^3.1.0",
        "shebang-command": "^2.0.0",
        "which": "^2.0.1"
      },
      "engines": {
        "node": ">= 8"
      }
    },
    "node_modules/debug": {
      "version": "4.4.3",
      "resolved": "https://registry.npmjs.org/debug/-/debug-4.4.3.tgz",
      "integrity": "sha512-RGwwWnwQvkVfavKVt22FGLw+xYSdzARwm0ru6DhTVA3umU5hZc28V3kO4stgYryrTlLpuvgI9GiijltAjNbcqA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ms": "^2.1.3"
      },
      "engines": {
        "node": ">=6.0"
      },
      "peerDependenciesMeta": {
        "supports-color": {
          "optional": true
        }
      }
    },
    "node_modules/deep-eql": {
      "version": "4.1.4",
      "resolved": "https://registry.npmjs.org/deep-eql/-/deep-eql-4.1.4.tgz",
      "integrity": "sha512-SUwdGfqdKOwxCPeVYjwSyRpJ7Z+fhpwIAtmCUdZIWZ/YP5R9WAsyuSgpLVDi9bjWoN2LXHNss/dk3urXtdQxGg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "type-detect": "^4.0.0"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/diff-sequences": {
      "version": "29.6.3",
      "resolved": "https://registry.npmjs.org/diff-sequences/-/diff-sequences-29.6.3.tgz",
      "integrity": "sha512-EjePK1srD3P08o2j4f0ExnylqRs5B9tJjcp9t1krH2qRi8CCdsYfwe9JgSLurFBWwq4uOlipzfk5fHNvwFKr8Q==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": "^14.15.0 || ^16.10.0 || >=18.0.0"
      }
    },
    "node_modules/esbuild": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/esbuild/-/esbuild-0.20.2.tgz",
      "integrity": "sha512-WdOOppmUNU+IbZ0PaDiTst80zjnrOkyJNHoKupIcVyU8Lvla3Ugx94VzkQ32Ijqd7UhHJy75gNWDMUekcrSJ6g==",
      "dev": true,
      "hasInstallScript": true,
      "license": "MIT",
      "bin": {
        "esbuild": "bin/esbuild"
      },
      "engines": {
        "node": ">=12"
      },
      "optionalDependencies": {
        "@esbuild/aix-ppc64": "0.20.2",
        "@esbuild/android-arm": "0.20.2",
        "@esbuild/android-arm64": "0.20.2",
        "@esbuild/android-x64": "0.20.2",
        "@esbuild/darwin-arm64": "0.20.2",
        "@esbuild/darwin-x64": "0.20.2",
        "@esbuild/freebsd-arm64": "0.20.2",
        "@esbuild/freebsd-x64": "0.20.2",
        "@esbuild/linux-arm": "0.20.2",
        "@esbuild/linux-arm64": "0.20.2",
        "@esbuild/linux-ia32": "0.20.2",
        "@esbuild/linux-loong64": "0.20.2",
        "@esbuild/linux-mips64el": "0.20.2",
        "@esbuild/linux-ppc64": "0.20.2",
        "@esbuild/linux-riscv64": "0.20.2",
        "@esbuild/linux-s390x": "0.20.2",
        "@esbuild/linux-x64": "0.20.2",
        "@esbuild/netbsd-x64": "0.20.2",
        "@esbuild/openbsd-x64": "0.20.2",
        "@esbuild/sunos-x64": "0.20.2",
        "@esbuild/win32-arm64": "0.20.2",
        "@esbuild/win32-ia32": "0.20.2",
        "@esbuild/win32-x64": "0.20.2"
      }
    },
    "node_modules/estree-walker": {
      "version": "3.0.3",
      "resolved": "https://registry.npmjs.org/estree-walker/-/estree-walker-3.0.3.tgz",
      "integrity": "sha512-7RUKfXgSMMkzt6ZuXmqapOurLGPPfgj6l9uRZ7lRGolvk0y2yocc35LdcxKC5PQZdn2DMqioAQ2NoWcrTKmm6g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/estree": "^1.0.0"
      }
    },
    "node_modules/execa": {
      "version": "8.0.1",
      "resolved": "https://registry.npmjs.org/execa/-/execa-8.0.1.tgz",
      "integrity": "sha512-VyhnebXciFV2DESc+p6B+y0LjSm0krU4OgJN44qFAhBY0TJ+1V61tYD2+wHusZ6F9n5K+vl8k0sTy7PEfV4qpg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "cross-spawn": "^7.0.3",
        "get-stream": "^8.0.1",
        "human-signals": "^5.0.0",
        "is-stream": "^3.0.0",
        "merge-stream": "^2.0.0",
        "npm-run-path": "^5.1.0",
        "onetime": "^6.0.0",
        "signal-exit": "^4.1.0",
        "strip-final-newline": "^3.0.0"
      },
      "engines": {
        "node": ">=16.17"
      },
      "funding": {
        "url": "https://github.com/sindresorhus/execa?sponsor=1"
      }
    },
    "node_modules/fsevents": {
      "version": "2.3.3",
      "resolved": "https://registry.npmjs.org/fsevents/-/fsevents-2.3.3.tgz",
      "integrity": "sha512-5xoDfX+fL7faATnagmWPpbFtwh/R77WmMMqqHGS65C3vvB0YHrgF+B1YmZ3441tMj5n63k0212XNoJwzlhffQw==",
      "dev": true,
      "hasInstallScript": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": "^8.16.0 || ^10.6.0 || >=11.0.0"
      }
    },
    "node_modules/get-func-name": {
      "version": "2.0.2",
      "resolved": "https://registry.npmjs.org/get-func-name/-/get-func-name-2.0.2.tgz",
      "integrity": "sha512-8vXOvuE167CtIc3OyItco7N/dpRtBbYOsPsXCz7X/PMnlGjYjSGuZJgM1Y7mmew7BKf9BqvLX2tnOVy1BBUsxQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": "*"
      }
    },
    "node_modules/get-stream": {
      "version": "8.0.1",
      "resolved": "https://registry.npmjs.org/get-stream/-/get-stream-8.0.1.tgz",
      "integrity": "sha512-VaUJspBffn/LMCJVoMvSAdmscJyS1auj5Zulnn5UoYcY531UWmdwhRWkcGKnGU93m5HSXP9LP2usOryrBtQowA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=16"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/human-signals": {
      "version": "5.0.0",
      "resolved": "https://registry.npmjs.org/human-signals/-/human-signals-5.0.0.tgz",
      "integrity": "sha512-AXcZb6vzzrFAUE61HnN4mpLqd/cSIwNQjtNWR0euPm6y0iqx3G4gOXaIDdtdDwZmhwe82LA6+zinmW4UBWVePQ==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": ">=16.17.0"
      }
    },
    "node_modules/is-stream": {
      "version": "3.0.0",
      "resolved": "https://registry.npmjs.org/is-stream/-/is-stream-3.0.0.tgz",
      "integrity": "sha512-LnQR4bZ9IADDRSkvpqMGvt/tEJWclzklNgSw48V5EAaAeDd6qGvN8ei6k5p0tvxSR171VmGyHuTiAOfxAbr8kA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": "^12.20.0 || ^14.13.1 || >=16.0.0"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/isexe": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/isexe/-/isexe-2.0.0.tgz",
      "integrity": "sha512-RHxMLp9lnKHGHRng9QFhRCMbYAcVpn69smSGcq3f36xjgVVWThj4qqLbTLlq7Ssj8B+fIQ1EuCEGI2lKsyQeIw==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/js-tokens": {
      "version": "9.0.1",
      "resolved": "https://registry.npmjs.org/js-tokens/-/js-tokens-9.0.1.tgz",
      "integrity": "sha512-mxa9E9ITFOt0ban3j6L5MpjwegGz6lBQmM1IJkWeBZGcMxto50+eWdjC/52xDbS2vy0k7vIMK0Fe2wfL9OQSpQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/local-pkg": {
      "version": "0.5.1",
      "resolved": "https://registry.npmjs.org/local-pkg/-/local-pkg-0.5.1.tgz",
      "integrity": "sha512-9rrA30MRRP3gBD3HTGnC6cDFpaE1kVDWxWgqWJUN0RvDNAo+Nz/9GxB+nHOH0ifbVFy0hSA1V6vFDvnx54lTEQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "mlly": "^1.7.3",
        "pkg-types": "^1.2.1"
      },
      "engines": {
        "node": ">=14"
      },
      "funding": {
        "url": "https://github.com/sponsors/antfu"
      }
    },
    "node_modules/loupe": {
      "version": "2.3.7",
      "resolved": "https://registry.npmjs.org/loupe/-/loupe-2.3.7.tgz",
      "integrity": "sha512-zSMINGVYkdpYSOBmLi0D1Uo7JU9nVdQKrHxC8eYlV+9YKK9WePqAlL7lSlorG/U2Fw1w0hTBmaa/jrQ3UbPHtA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "get-func-name": "^2.0.1"
      }
    },
    "node_modules/magic-string": {
      "version": "0.30.21",
      "resolved": "https://registry.npmjs.org/magic-string/-/magic-string-0.30.21.tgz",
      "integrity": "sha512-vd2F4YUyEXKGcLHoq+TEyCjxueSeHnFxyyjNp80yg0XV4vUhnDer/lvvlqM/arB5bXQN5K2/3oinyCRyx8T2CQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/sourcemap-codec": "^1.5.5"
      }
    },
    "node_modules/merge-stream": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/merge-stream/-/merge-stream-2.0.0.tgz",
      "integrity": "sha512-abv/qOcuPfk3URPfDzmZU1LKmuw8kT+0nIHvKrKgFrwifol/doWcdA4ZqsWQ8ENrFKkd67Mfpo/LovbIUsbt3w==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/mimic-fn": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/mimic-fn/-/mimic-fn-4.0.0.tgz",
      "integrity": "sha512-vqiC06CuhBTUdZH+RYl8sFrL096vA45Ok5ISO6sE/Mr1jRbGH4Csnhi8f3wKVl7x8mO4Au7Ir9D3Oyv1VYMFJw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/mlly": {
      "version": "1.8.2",
      "resolved": "https://registry.npmjs.org/mlly/-/mlly-1.8.2.tgz",
      "integrity": "sha512-d+ObxMQFmbt10sretNDytwt85VrbkhhUA/JBGm1MPaWJ65Cl4wOgLaB1NYvJSZ0Ef03MMEU/0xpPMXUIQ29UfA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "acorn": "^8.16.0",
        "pathe": "^2.0.3",
        "pkg-types": "^1.3.1",
        "ufo": "^1.6.3"
      }
    },
    "node_modules/mlly/node_modules/pathe": {
      "version": "2.0.3",
      "resolved": "https://registry.npmjs.org/pathe/-/pathe-2.0.3.tgz",
      "integrity": "sha512-WUjGcAqP1gQacoQe+OBJsFA7Ld4DyXuUIjZ5cc75cLHvJ7dtNsTugphxIADwspS+AraAUePCKrSVtPLFj/F88w==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/moment": {
      "version": "2.29.4",
      "resolved": "https://registry.npmjs.org/moment/-/moment-2.29.4.tgz",
      "integrity": "sha512-5LC9SOxjSc2HF6vO2CyuTDNivEdoz2IvyJJGj6X8DJ0eFyfszE0QiEd+iXmBvUP3WHxSjFH/vIsA0EN00cgr8w==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": "*"
      }
    },
    "node_modules/ms": {
      "version": "2.1.3",
      "resolved": "https://registry.npmjs.org/ms/-/ms-2.1.3.tgz",
      "integrity": "sha512-6FlzubTLZG3J2a/NVCAleEhjzq5oxgHyaCU9yYXvcLsvoVaHJq/s5xXI6/XXP6tz7R9xAOtHnSO/tXtF3WRTlA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/nanoid": {
      "version": "3.3.18",
      "resolved": "https://registry.npmjs.org/nanoid/-/nanoid-3.3.18.tgz",
      "integrity": "sha512-DTg4MJbGMWkfi6VZFdNt2/caMbQy4Ou+Op/hJQvGEWcnVfoA1QA+xzRKAzw9jD6+GVOOeYr/mIcuDSdug6F6+w==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "bin": {
        "nanoid": "bin/nanoid.cjs"
      },
      "engines": {
        "node": "^10 || ^12 || ^13.7 || ^14 || >=15.0.1"
      }
    },
    "node_modules/npm-run-path": {
      "version": "5.3.0",
      "resolved": "https://registry.npmjs.org/npm-run-path/-/npm-run-path-5.3.0.tgz",
      "integrity": "sha512-ppwTtiJZq0O/ai0z7yfudtBpWIoxM8yE6nHi1X47eFR2EWORqfbu6CnPlNsjeN683eT0qG6H/Pyf9fCcvjnnnQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "path-key": "^4.0.0"
      },
      "engines": {
        "node": "^12.20.0 || ^14.13.1 || >=16.0.0"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/npm-run-path/node_modules/path-key": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/path-key/-/path-key-4.0.0.tgz",
      "integrity": "sha512-haREypq7xkM7ErfgIyA0z+Bj4AGKlMSdlQE2jvJo6huWD1EdkKYV+G/T4nq0YEF2vgTT8kqMFKo1uHn950r4SQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/obsidian": {
      "version": "1.13.1",
      "resolved": "https://registry.npmjs.org/obsidian/-/obsidian-1.13.1.tgz",
      "integrity": "sha512-qtTEA2pmhJzhuhJqzbBFRYhpIOqvW+krDYjtFynv66KbxBbumHBlsJfWw3I4jtnK/6fZwbQhCrmmDdRwXmX56w==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/codemirror": "5.60.8",
        "moment": "2.29.4"
      },
      "peerDependencies": {
        "@codemirror/state": "6.5.0",
        "@codemirror/view": "6.38.6"
      }
    },
    "node_modules/onetime": {
      "version": "6.0.0",
      "resolved": "https://registry.npmjs.org/onetime/-/onetime-6.0.0.tgz",
      "integrity": "sha512-1FlR+gjXK7X+AsAHso35MnyN5KqGwJRi/31ft6x0M194ht7S+rWAvd7PHss9xSKMzE0asv1pyIHaJYq+BbacAQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "mimic-fn": "^4.0.0"
      },
      "engines": {
        "node": ">=12"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/p-limit": {
      "version": "5.0.0",
      "resolved": "https://registry.npmjs.org/p-limit/-/p-limit-5.0.0.tgz",
      "integrity": "sha512-/Eaoq+QyLSiXQ4lyYV23f14mZRQcXnxfHrN0vCai+ak9G0pp9iEQukIIZq5NccEvwRB8PUnZT0KsOoDCINS1qQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "yocto-queue": "^1.0.0"
      },
      "engines": {
        "node": ">=18"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/path-key": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/path-key/-/path-key-3.1.1.tgz",
      "integrity": "sha512-ojmeN0qd+y0jszEtoY48r0Peq5dwMEkIlCOu6Q5f41lfkswXuKtYrhgoTpLnyIcHm24Uhqx+5Tqm2InSwLhE6Q==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/pathe": {
      "version": "1.1.2",
      "resolved": "https://registry.npmjs.org/pathe/-/pathe-1.1.2.tgz",
      "integrity": "sha512-whLdWMYL2TwI08hn8/ZqAbrVemu0LNaNNJZX73O6qaIdCTfXutsLhMkjdENX0qhsQ9uIimo4/aQOmXkoon2nDQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/pathval": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/pathval/-/pathval-1.1.1.tgz",
      "integrity": "sha512-Dp6zGqpTdETdR63lehJYPeIOqpiNBNtc7BpWSLrOje7UaIsE5aY92r/AunQA7rsXvet3lrJ3JnZX29UPTKXyKQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": "*"
      }
    },
    "node_modules/picocolors": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/picocolors/-/picocolors-1.1.1.tgz",
      "integrity": "sha512-xceH2snhtb5M9liqDsmEw56le376mTZkEX/jEb/RxNFyegNul7eNslCXP9FDj/Lcu0X8KEyMceP2ntpaHrDEVA==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/pkg-types": {
      "version": "1.3.1",
      "resolved": "https://registry.npmjs.org/pkg-types/-/pkg-types-1.3.1.tgz",
      "integrity": "sha512-/Jm5M4RvtBFVkKWRu2BLUTNP8/M2a+UwuAX+ae4770q1qVGtfjG+WTCupoZixokjmHiry8uI+dlY8KXYV5HVVQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "confbox": "^0.1.8",
        "mlly": "^1.7.4",
        "pathe": "^2.0.1"
      }
    },
    "node_modules/pkg-types/node_modules/pathe": {
      "version": "2.0.3",
      "resolved": "https://registry.npmjs.org/pathe/-/pathe-2.0.3.tgz",
      "integrity": "sha512-WUjGcAqP1gQacoQe+OBJsFA7Ld4DyXuUIjZ5cc75cLHvJ7dtNsTugphxIADwspS+AraAUePCKrSVtPLFj/F88w==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/postcss": {
      "version": "8.5.26",
      "resolved": "https://registry.npmjs.org/postcss/-/postcss-8.5.26.tgz",
      "integrity": "sha512-u82N74LFzG8ca+dD8puPnplTXoGH4fTPpVGuIbt36G3qvNlkvfD0lEAZSxaly3KX8TS/L1A1gsCEmvKmBcVbkQ==",
      "dev": true,
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/postcss/"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/postcss"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "nanoid": "^3.3.17",
        "picocolors": "^1.1.1",
        "source-map-js": "^1.2.1"
      },
      "engines": {
        "node": "^10 || ^12 || >=14"
      }
    },
    "node_modules/pretty-format": {
      "version": "29.7.0",
      "resolved": "https://registry.npmjs.org/pretty-format/-/pretty-format-29.7.0.tgz",
      "integrity": "sha512-Pdlw/oPxN+aXdmM9R00JVC9WVFoCLTKJvDVLgmJ+qAffBMxsV85l/Lu7sNx4zSzPyoL2euImuEwHhOXdEgNFZQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jest/schemas": "^29.6.3",
        "ansi-styles": "^5.0.0",
        "react-is": "^18.0.0"
      },
      "engines": {
        "node": "^14.15.0 || ^16.10.0 || >=18.0.0"
      }
    },
    "node_modules/react-is": {
      "version": "18.3.1",
      "resolved": "https://registry.npmjs.org/react-is/-/react-is-18.3.1.tgz",
      "integrity": "sha512-/LLMVyas0ljjAtoYiPqYiL8VWXzUUdThrmU5+n20DZv+a+ClRoevUzw5JxU+Ieh5/c87ytoTBV9G1FiKfNJdmg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/rollup": {
      "version": "4.63.0",
      "resolved": "https://registry.npmjs.org/rollup/-/rollup-4.63.0.tgz",
      "integrity": "sha512-T5vnZ2y4QqC3/4P+w2+JO+Q/OVdnPsv4XcSYJYMEn0R9/jjl5AgLwO9LAZMzP2lN71O6pypn91rB7lDstUkfrQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/estree": "1.0.9"
      },
      "bin": {
        "rollup": "dist/bin/rollup"
      },
      "engines": {
        "node": ">=18.0.0",
        "npm": ">=8.0.0"
      },
      "optionalDependencies": {
        "@napi-rs/lzma-linux-x64-gnu": "1.5.1",
        "@rollup/rollup-android-arm-eabi": "4.63.0",
        "@rollup/rollup-android-arm64": "4.63.0",
        "@rollup/rollup-darwin-arm64": "4.63.0",
        "@rollup/rollup-darwin-x64": "4.63.0",
        "@rollup/rollup-freebsd-arm64": "4.63.0",
        "@rollup/rollup-freebsd-x64": "4.63.0",
        "@rollup/rollup-linux-arm-gnueabihf": "4.63.0",
        "@rollup/rollup-linux-arm-musleabihf": "4.63.0",
        "@rollup/rollup-linux-arm64-gnu": "4.63.0",
        "@rollup/rollup-linux-arm64-musl": "4.63.0",
        "@rollup/rollup-linux-loong64-gnu": "4.63.0",
        "@rollup/rollup-linux-loong64-musl": "4.63.0",
        "@rollup/rollup-linux-ppc64-gnu": "4.63.0",
        "@rollup/rollup-linux-ppc64-musl": "4.63.0",
        "@rollup/rollup-linux-riscv64-gnu": "4.63.0",
        "@rollup/rollup-linux-riscv64-musl": "4.63.0",
        "@rollup/rollup-linux-s390x-gnu": "4.63.0",
        "@rollup/rollup-linux-x64-gnu": "4.63.0",
        "@rollup/rollup-linux-x64-musl": "4.63.0",
        "@rollup/rollup-openbsd-x64": "4.63.0",
        "@rollup/rollup-openharmony-arm64": "4.63.0",
        "@rollup/rollup-win32-arm64-msvc": "4.63.0",
        "@rollup/rollup-win32-ia32-msvc": "4.63.0",
        "@rollup/rollup-win32-x64-gnu": "4.63.0",
        "@rollup/rollup-win32-x64-msvc": "4.63.0",
        "fsevents": "~2.3.2"
      }
    },
    "node_modules/shebang-command": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/shebang-command/-/shebang-command-2.0.0.tgz",
      "integrity": "sha512-kHxr2zZpYtdmrN1qDjrrX/Z1rR1kG8Dx+gkpK1G4eXmvXswmcE1hTWBWYUzlraYw1/yZp6YuDY77YtvbN0dmDA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "shebang-regex": "^3.0.0"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/shebang-regex": {
      "version": "3.0.0",
      "resolved": "https://registry.npmjs.org/shebang-regex/-/shebang-regex-3.0.0.tgz",
      "integrity": "sha512-7++dFhtcx3353uBaq8DDR4NuxBetBzC7ZQOhmTQInHEd6bSrXdiEyzCvG07Z44UYdLShWUyXt5M/yhz8ekcb1A==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/siginfo": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/siginfo/-/siginfo-2.0.0.tgz",
      "integrity": "sha512-ybx0WO1/8bSBLEWXZvEd7gMW3Sn3JFlW3TvX1nREbDLRNQNaeNN8WK0meBwPdAaOI7TtRRRJn/Es1zhrrCHu7g==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/signal-exit": {
      "version": "4.1.0",
      "resolved": "https://registry.npmjs.org/signal-exit/-/signal-exit-4.1.0.tgz",
      "integrity": "sha512-bzyZ1e88w9O1iNJbKnOlvYTrWPDl46O1bG0D3XInv+9tkPrxrN8jUUTiFlDkkmKWgn1M6CfIA13SuGqOa9Korw==",
      "dev": true,
      "license": "ISC",
      "engines": {
        "node": ">=14"
      },
      "funding": {
        "url": "https://github.com/sponsors/isaacs"
      }
    },
    "node_modules/source-map-js": {
      "version": "1.2.1",
      "resolved": "https://registry.npmjs.org/source-map-js/-/source-map-js-1.2.1.tgz",
      "integrity": "sha512-UXWMKhLOwVKb728IUtQPXxfYU+usdybtUrK/8uGE8CQMvrhOpwvzDBwj0QhSL7MQc7vIsISBG8VQ8+IDQxpfQA==",
      "dev": true,
      "license": "BSD-3-Clause",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/stackback": {
      "version": "0.0.2",
      "resolved": "https://registry.npmjs.org/stackback/-/stackback-0.0.2.tgz",
      "integrity": "sha512-1XMJE5fQo1jGH6Y/7ebnwPOBEkIEnT4QF32d5R1+VXdXveM0IBMJt8zfaxX1P3QhVwrYe+576+jkANtSS2mBbw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/std-env": {
      "version": "3.10.0",
      "resolved": "https://registry.npmjs.org/std-env/-/std-env-3.10.0.tgz",
      "integrity": "sha512-5GS12FdOZNliM5mAOxFRg7Ir0pWz8MdpYm6AY6VPkGpbA7ZzmbzNcBJQ0GPvvyWgcY7QAhCgf9Uy89I03faLkg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/strip-final-newline": {
      "version": "3.0.0",
      "resolved": "https://registry.npmjs.org/strip-final-newline/-/strip-final-newline-3.0.0.tgz",
      "integrity": "sha512-dOESqjYr96iWYylGObzd39EuNTa5VJxyvVAEm5Jnh7KGo75V43Hk1odPQkNDyXNmUR6k+gEiDVXnjB8HJ3crXw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/strip-literal": {
      "version": "2.1.1",
      "resolved": "https://registry.npmjs.org/strip-literal/-/strip-literal-2.1.1.tgz",
      "integrity": "sha512-631UJ6O00eNGfMiWG78ck80dfBab8X6IVFB51jZK5Icd7XAs60Z5y7QdSd/wGIklnWvRbUNloVzhOKKmutxQ6Q==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "js-tokens": "^9.0.1"
      },
      "funding": {
        "url": "https://github.com/sponsors/antfu"
      }
    },
    "node_modules/style-mod": {
      "version": "4.1.3",
      "resolved": "https://registry.npmjs.org/style-mod/-/style-mod-4.1.3.tgz",
      "integrity": "sha512-i/n8VsZydrugj3Iuzll8+x/00GH2vnYsk1eomD8QiRrSAeW6ItbCQDtfXCeJHd0iwiNagqjQkvpvREEPtW3IoQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/tinybench": {
      "version": "2.9.0",
      "resolved": "https://registry.npmjs.org/tinybench/-/tinybench-2.9.0.tgz",
      "integrity": "sha512-0+DUvqWMValLmha6lr4kD8iAMK1HzV0/aKnCtWb9v9641TnP/MFb7Pc2bxoxQjTXAErryXVgUOfv2YqNllqGeg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/tinypool": {
      "version": "0.8.4",
      "resolved": "https://registry.npmjs.org/tinypool/-/tinypool-0.8.4.tgz",
      "integrity": "sha512-i11VH5gS6IFeLY3gMBQ00/MmLncVP7JLXOw1vlgkytLmJK7QnEr7NXf0LBdxfmNPAeyetukOk0bOYrJrFGjYJQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=14.0.0"
      }
    },
    "node_modules/tinyspy": {
      "version": "2.2.1",
      "resolved": "https://registry.npmjs.org/tinyspy/-/tinyspy-2.2.1.tgz",
      "integrity": "sha512-KYad6Vy5VDWV4GH3fjpseMQ/XU2BhIYP7Vzd0LG44qRWm/Yt2WCOTicFdvmgo6gWaqooMQCawTtILVQJupKu7A==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=14.0.0"
      }
    },
    "node_modules/tslib": {
      "version": "2.6.2",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-2.6.2.tgz",
      "integrity": "sha512-AEYxH93jGFPn/a2iVAwW87VuUIkR1FVUKB77NwMF7nBTDkDrrT/Hpt/IrCJ0QXhW27jTBDcf5ZY7w6RiqTMw2Q==",
      "dev": true,
      "license": "0BSD"
    },
    "node_modules/type-detect": {
      "version": "4.1.0",
      "resolved": "https://registry.npmjs.org/type-detect/-/type-detect-4.1.0.tgz",
      "integrity": "sha512-Acylog8/luQ8L7il+geoSxhEkazvkslg7PSNKOX59mbB9cOveP5aq9h74Y7YU8yDpJwetzQQrfIwtf4Wp4LKcw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=4"
      }
    },
    "node_modules/typescript": {
      "version": "5.9.3",
      "resolved": "https://registry.npmjs.org/typescript/-/typescript-5.9.3.tgz",
      "integrity": "sha512-jl1vZzPDinLr9eUt3J/t7V6FgNEw9QjvBPdysz9KfQDD41fQrC2Y4vKQdiaUpFT4bXlb1RHhLpp8wtm6M5TgSw==",
      "dev": true,
      "license": "Apache-2.0",
      "bin": {
        "tsc": "bin/tsc",
        "tsserver": "bin/tsserver"
      },
      "engines": {
        "node": ">=14.17"
      }
    },
    "node_modules/ufo": {
      "version": "1.6.4",
      "resolved": "https://registry.npmjs.org/ufo/-/ufo-1.6.4.tgz",
      "integrity": "sha512-JFNbkD1Svwe0KvGi8GOeLcP4kAWQ609twvCdcHxq1oSL8svv39ZuSvajcD8B+5D0eL4+s1Is2D/O6KN3qcTeRA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/undici-types": {
      "version": "6.21.0",
      "resolved": "https://registry.npmjs.org/undici-types/-/undici-types-6.21.0.tgz",
      "integrity": "sha512-iwDZqg0QAGrg9Rav5H4n0M64c3mkR59cJ6wQp+7C4nI0gsmExaedaYLNO44eT4AtBBwjbTiGPMlt2Md0T9H9JQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/vite": {
      "version": "5.4.21",
      "resolved": "https://registry.npmjs.org/vite/-/vite-5.4.21.tgz",
      "integrity": "sha512-o5a9xKjbtuhY6Bi5S3+HvbRERmouabWbyUcpXXUA1u+GNUKoROi9byOJ8M0nHbHYHkYICiMlqxkg1KkYmm25Sw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "esbuild": "^0.21.3",
        "postcss": "^8.4.43",
        "rollup": "^4.20.0"
      },
      "bin": {
        "vite": "bin/vite.js"
      },
      "engines": {
        "node": "^18.0.0 || >=20.0.0"
      },
      "funding": {
        "url": "https://github.com/vitejs/vite?sponsor=1"
      },
      "optionalDependencies": {
        "fsevents": "~2.3.3"
      },
      "peerDependencies": {
        "@types/node": "^18.0.0 || >=20.0.0",
        "less": "*",
        "lightningcss": "^1.21.0",
        "sass": "*",
        "sass-embedded": "*",
        "stylus": "*",
        "sugarss": "*",
        "terser": "^5.4.0"
      },
      "peerDependenciesMeta": {
        "@types/node": {
          "optional": true
        },
        "less": {
          "optional": true
        },
        "lightningcss": {
          "optional": true
        },
        "sass": {
          "optional": true
        },
        "sass-embedded": {
          "optional": true
        },
        "stylus": {
          "optional": true
        },
        "sugarss": {
          "optional": true
        },
        "terser": {
          "optional": true
        }
      }
    },
    "node_modules/vite-node": {
      "version": "1.6.1",
      "resolved": "https://registry.npmjs.org/vite-node/-/vite-node-1.6.1.tgz",
      "integrity": "sha512-YAXkfvGtuTzwWbDSACdJSg4A4DZiAqckWe90Zapc/sEX3XvHcw1NdurM/6od8J207tSDqNbSsgdCacBgvJKFuA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "cac": "^6.7.14",
        "debug": "^4.3.4",
        "pathe": "^1.1.1",
        "picocolors": "^1.0.0",
        "vite": "^5.0.0"
      },
      "bin": {
        "vite-node": "vite-node.mjs"
      },
      "engines": {
        "node": "^18.0.0 || >=20.0.0"
      },
      "funding": {
        "url": "https://opencollective.com/vitest"
      }
    },
    "node_modules/vite/node_modules/@esbuild/aix-ppc64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/aix-ppc64/-/aix-ppc64-0.21.5.tgz",
      "integrity": "sha512-1SDgH6ZSPTlggy1yI6+Dbkiz8xzpHJEVAlF/AM1tHPLsf5STom9rwtjE4hKAF20FfXXNTFqEYXyJNWh1GiZedQ==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "aix"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/android-arm": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/android-arm/-/android-arm-0.21.5.tgz",
      "integrity": "sha512-vCPvzSjpPHEi1siZdlvAlsPxXl7WbOVUBBAowWug4rJHb68Ox8KualB+1ocNvT5fjv6wpkX6o/iEpbDrf68zcg==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/android-arm64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/android-arm64/-/android-arm64-0.21.5.tgz",
      "integrity": "sha512-c0uX9VAUBQ7dTDCjq+wdyGLowMdtR/GoC2U5IYk/7D1H1JYC0qseD7+11iMP2mRLN9RcCMRcjC4YMclCzGwS/A==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/android-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/android-x64/-/android-x64-0.21.5.tgz",
      "integrity": "sha512-D7aPRUUNHRBwHxzxRvp856rjUHRFW1SdQATKXH2hqA0kAZb1hKmi02OpYRacl0TxIGz/ZmXWlbZgjwWYaCakTA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/darwin-arm64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/darwin-arm64/-/darwin-arm64-0.21.5.tgz",
      "integrity": "sha512-DwqXqZyuk5AiWWf3UfLiRDJ5EDd49zg6O9wclZ7kUMv2WRFr4HKjXp/5t8JZ11QbQfUS6/cRCKGwYhtNAY88kQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/darwin-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/darwin-x64/-/darwin-x64-0.21.5.tgz",
      "integrity": "sha512-se/JjF8NlmKVG4kNIuyWMV/22ZaerB+qaSi5MdrXtd6R08kvs2qCN4C09miupktDitvh8jRFflwGFBQcxZRjbw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/freebsd-arm64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/freebsd-arm64/-/freebsd-arm64-0.21.5.tgz",
      "integrity": "sha512-5JcRxxRDUJLX8JXp/wcBCy3pENnCgBR9bN6JsY4OmhfUtIHe3ZW0mawA7+RDAcMLrMIZaf03NlQiX9DGyB8h4g==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/freebsd-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/freebsd-x64/-/freebsd-x64-0.21.5.tgz",
      "integrity": "sha512-J95kNBj1zkbMXtHVH29bBriQygMXqoVQOQYA+ISs0/2l3T9/kj42ow2mpqerRBxDJnmkUDCaQT/dfNXWX/ZZCQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/linux-arm": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-arm/-/linux-arm-0.21.5.tgz",
      "integrity": "sha512-bPb5AHZtbeNGjCKVZ9UGqGwo8EUu4cLq68E95A53KlxAPRmUyYv2D6F0uUI65XisGOL1hBP5mTronbgo+0bFcA==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/linux-arm64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-arm64/-/linux-arm64-0.21.5.tgz",
      "integrity": "sha512-ibKvmyYzKsBeX8d8I7MH/TMfWDXBF3db4qM6sy+7re0YXya+K1cem3on9XgdT2EQGMu4hQyZhan7TeQ8XkGp4Q==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/linux-ia32": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-ia32/-/linux-ia32-0.21.5.tgz",
      "integrity": "sha512-YvjXDqLRqPDl2dvRODYmmhz4rPeVKYvppfGYKSNGdyZkA01046pLWyRKKI3ax8fbJoK5QbxblURkwK/MWY18Tg==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/linux-loong64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-loong64/-/linux-loong64-0.21.5.tgz",
      "integrity": "sha512-uHf1BmMG8qEvzdrzAqg2SIG/02+4/DHB6a9Kbya0XDvwDEKCoC8ZRWI5JJvNdUjtciBGFQ5PuBlpEOXQj+JQSg==",
      "cpu": [
        "loong64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/linux-mips64el": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-mips64el/-/linux-mips64el-0.21.5.tgz",
      "integrity": "sha512-IajOmO+KJK23bj52dFSNCMsz1QP1DqM6cwLUv3W1QwyxkyIWecfafnI555fvSGqEKwjMXVLokcV5ygHW5b3Jbg==",
      "cpu": [
        "mips64el"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/linux-ppc64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-ppc64/-/linux-ppc64-0.21.5.tgz",
      "integrity": "sha512-1hHV/Z4OEfMwpLO8rp7CvlhBDnjsC3CttJXIhBi+5Aj5r+MBvy4egg7wCbe//hSsT+RvDAG7s81tAvpL2XAE4w==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/linux-riscv64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-riscv64/-/linux-riscv64-0.21.5.tgz",
      "integrity": "sha512-2HdXDMd9GMgTGrPWnJzP2ALSokE/0O5HhTUvWIbD3YdjME8JwvSCnNGBnTThKGEB91OZhzrJ4qIIxk/SBmyDDA==",
      "cpu": [
        "riscv64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/linux-s390x": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-s390x/-/linux-s390x-0.21.5.tgz",
      "integrity": "sha512-zus5sxzqBJD3eXxwvjN1yQkRepANgxE9lgOW2qLnmr8ikMTphkjgXu1HR01K4FJg8h1kEEDAqDcZQtbrRnB41A==",
      "cpu": [
        "s390x"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/linux-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-x64/-/linux-x64-0.21.5.tgz",
      "integrity": "sha512-1rYdTpyv03iycF1+BhzrzQJCdOuAOtaqHTWJZCWvijKD2N5Xu0TtVC8/+1faWqcP9iBCWOmjmhoH94dH82BxPQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/netbsd-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/netbsd-x64/-/netbsd-x64-0.21.5.tgz",
      "integrity": "sha512-Woi2MXzXjMULccIwMnLciyZH4nCIMpWQAs049KEeMvOcNADVxo0UBIQPfSmxB3CWKedngg7sWZdLvLczpe0tLg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "netbsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/openbsd-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/openbsd-x64/-/openbsd-x64-0.21.5.tgz",
      "integrity": "sha512-HLNNw99xsvx12lFBUwoT8EVCsSvRNDVxNpjZ7bPn947b8gJPzeHWyNVhFsaerc0n3TsbOINvRP2byTZ5LKezow==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openbsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/sunos-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/sunos-x64/-/sunos-x64-0.21.5.tgz",
      "integrity": "sha512-6+gjmFpfy0BHU5Tpptkuh8+uw3mnrvgs+dSPQXQOv3ekbordwnzTVEb4qnIvQcYXq6gzkyTnoZ9dZG+D4garKg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "sunos"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/win32-arm64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-arm64/-/win32-arm64-0.21.5.tgz",
      "integrity": "sha512-Z0gOTd75VvXqyq7nsl93zwahcTROgqvuAcYDUr+vOv8uHhNSKROyU961kgtCD1e95IqPKSQKH7tBTslnS3tA8A==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/win32-ia32": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-ia32/-/win32-ia32-0.21.5.tgz",
      "integrity": "sha512-SWXFF1CL2RVNMaVs+BBClwtfZSvDgtL//G/smwAc5oVK/UPu2Gu9tIaRgFmYFFKrmg3SyAjSrElf0TiJ1v8fYA==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/@esbuild/win32-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-x64/-/win32-x64-0.21.5.tgz",
      "integrity": "sha512-tQd/1efJuzPC6rCFwEvLtci/xNFcTZknmXs98FYDfGE4wP9ClFV98nyKrzJKVPMhdDnjzLhdUyMX4PsQAPjwIw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/vite/node_modules/esbuild": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/esbuild/-/esbuild-0.21.5.tgz",
      "integrity": "sha512-mg3OPMV4hXywwpoDxu3Qda5xCKQi+vCTZq8S9J/EpkhB2HzKXq4SNFZE3+NK93JYxc8VMSep+lOUSC/RVKaBqw==",
      "dev": true,
      "hasInstallScript": true,
      "license": "MIT",
      "bin": {
        "esbuild": "bin/esbuild"
      },
      "engines": {
        "node": ">=12"
      },
      "optionalDependencies": {
        "@esbuild/aix-ppc64": "0.21.5",
        "@esbuild/android-arm": "0.21.5",
        "@esbuild/android-arm64": "0.21.5",
        "@esbuild/android-x64": "0.21.5",
        "@esbuild/darwin-arm64": "0.21.5",
        "@esbuild/darwin-x64": "0.21.5",
        "@esbuild/freebsd-arm64": "0.21.5",
        "@esbuild/freebsd-x64": "0.21.5",
        "@esbuild/linux-arm": "0.21.5",
        "@esbuild/linux-arm64": "0.21.5",
        "@esbuild/linux-ia32": "0.21.5",
        "@esbuild/linux-loong64": "0.21.5",
        "@esbuild/linux-mips64el": "0.21.5",
        "@esbuild/linux-ppc64": "0.21.5",
        "@esbuild/linux-riscv64": "0.21.5",
        "@esbuild/linux-s390x": "0.21.5",
        "@esbuild/linux-x64": "0.21.5",
        "@esbuild/netbsd-x64": "0.21.5",
        "@esbuild/openbsd-x64": "0.21.5",
        "@esbuild/sunos-x64": "0.21.5",
        "@esbuild/win32-arm64": "0.21.5",
        "@esbuild/win32-ia32": "0.21.5",
        "@esbuild/win32-x64": "0.21.5"
      }
    },
    "node_modules/vitest": {
      "version": "1.6.1",
      "resolved": "https://registry.npmjs.org/vitest/-/vitest-1.6.1.tgz",
      "integrity": "sha512-Ljb1cnSJSivGN0LqXd/zmDbWEM0RNNg2t1QW/XUhYl/qPqyu7CsqeWtqQXHVaJsecLPuDoak2oJcZN2QoRIOag==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@vitest/expect": "1.6.1",
        "@vitest/runner": "1.6.1",
        "@vitest/snapshot": "1.6.1",
        "@vitest/spy": "1.6.1",
        "@vitest/utils": "1.6.1",
        "acorn-walk": "^8.3.2",
        "chai": "^4.3.10",
        "debug": "^4.3.4",
        "execa": "^8.0.1",
        "local-pkg": "^0.5.0",
        "magic-string": "^0.30.5",
        "pathe": "^1.1.1",
        "picocolors": "^1.0.0",
        "std-env": "^3.5.0",
        "strip-literal": "^2.0.0",
        "tinybench": "^2.5.1",
        "tinypool": "^0.8.3",
        "vite": "^5.0.0",
        "vite-node": "1.6.1",
        "why-is-node-running": "^2.2.2"
      },
      "bin": {
        "vitest": "vitest.mjs"
      },
      "engines": {
        "node": "^18.0.0 || >=20.0.0"
      },
      "funding": {
        "url": "https://opencollective.com/vitest"
      },
      "peerDependencies": {
        "@edge-runtime/vm": "*",
        "@types/node": "^18.0.0 || >=20.0.0",
        "@vitest/browser": "1.6.1",
        "@vitest/ui": "1.6.1",
        "happy-dom": "*",
        "jsdom": "*"
      },
      "peerDependenciesMeta": {
        "@edge-runtime/vm": {
          "optional": true
        },
        "@types/node": {
          "optional": true
        },
        "@vitest/browser": {
          "optional": true
        },
        "@vitest/ui": {
          "optional": true
        },
        "happy-dom": {
          "optional": true
        },
        "jsdom": {
          "optional": true
        }
      }
    },
    "node_modules/w3c-keyname": {
      "version": "2.2.8",
      "resolved": "https://registry.npmjs.org/w3c-keyname/-/w3c-keyname-2.2.8.tgz",
      "integrity": "sha512-dpojBhNsCNN7T82Tm7k26A6G9ML3NkhDsnw9n/eoxSRlVBB4CEtIQ/KTCLI2Fwf3ataSXRhYFkQi3SlnFwPvPQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/which": {
      "version": "2.0.2",
      "resolved": "https://registry.npmjs.org/which/-/which-2.0.2.tgz",
      "integrity": "sha512-BLI3Tl1TW3Pvl70l3yq3Y64i+awpwXqsGBYWkkqMtnbXgrMD+yj7rhW0kuEDxzJaYXGjEW5ogapKNMEKNMjibA==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "isexe": "^2.0.0"
      },
      "bin": {
        "node-which": "bin/node-which"
      },
      "engines": {
        "node": ">= 8"
      }
    },
    "node_modules/why-is-node-running": {
      "version": "2.3.0",
      "resolved": "https://registry.npmjs.org/why-is-node-running/-/why-is-node-running-2.3.0.tgz",
      "integrity": "sha512-hUrmaWBdVDcxvYqnyh09zunKzROWjbZTiNy8dBEjkS7ehEDQibXJ7XvlmtbwuTclUiIyN+CyXQD4Vmko8fNm8w==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "siginfo": "^2.0.0",
        "stackback": "0.0.2"
      },
      "bin": {
        "why-is-node-running": "cli.js"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/yocto-queue": {
      "version": "1.2.2",
      "resolved": "https://registry.npmjs.org/yocto-queue/-/yocto-queue-1.2.2.tgz",
      "integrity": "sha512-4LCcse/U2MHZ63HAJVE+v71o7yOdIe4cZ70Wpf8D/IyjDKYQLV5GD46B+hSTjJsvV5PztjvHoU580EftxjDZFQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12.20"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    }
  }
}

```

## styles.css

```css
/* Base structural rules. Visibility is entirely class-driven (never
   element.style from JS), so CSS snippets can freely override any part,
   and hover-reveal can win over expanded/collapsed state through normal
   specificity instead of fighting inline styles. */
.inline-fold-wrapper {
  cursor: pointer;
}
.inline-fold-wrapper .inline-fold-trigger,
.inline-fold-wrapper .inline-fold-content {
  cursor: pointer;
}
.inline-fold-wrapper .inline-fold-content {
  display: none;
}
.inline-fold-wrapper.is-expanded .inline-fold-trigger {
  display: none;
}
.inline-fold-wrapper.is-expanded .inline-fold-content {
  display: inline;
}
.inline-fold-wrapper.is-hover-revealed:not(.is-expanded) .inline-fold-trigger {
  display: none;
}
.inline-fold-wrapper.is-hover-revealed:not(.is-expanded) .inline-fold-content {
  display: inline;
}

.inline-fold-icon {
  display: inline-flex;
  align-items: center;
  vertical-align: -0.15em;
  margin-right: 3px;
}
.inline-fold-icon svg {
  width: 0.9em;
  height: 0.9em;
}

/* Rich content rendered inside a fold's revealed content (bold/italic/
   code/links/wikilinks — see core/inlineMarkdown.ts). Kept minimal and
   inheriting rather than imposing a specific look, since it's rendering
   *inside* one of the theme rules above and shouldn't fight it. */
.inline-fold-content code {
  font-family: var(--font-monospace);
  background-color: var(--code-background, var(--background-modifier-form-field));
  padding: 0 3px;
  border-radius: 3px;
}
.inline-fold-content a.internal-link,
.inline-fold-content a {
  color: var(--link-color, var(--text-accent));
  text-decoration: none;
}
.inline-fold-content a.internal-link:hover,
.inline-fold-content a:hover {
  text-decoration: underline;
}

/* A short, tasteful pop when content becomes visible — deliberately not
   applied to the trigger's reappearance on collapse, or to the initial
   render of a note (both would just add visual noise). Using @keyframes
   rather than a `transition` sidesteps the fact that `display` can't be
   transitioned: an `animation` still plays correctly the moment an
   element starts matching a rule that also flips its `display`. */
@keyframes inline-fold-reveal {
  from {
    opacity: 0;
    transform: translateY(-2px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.inline-fold-wrapper.is-expanded .inline-fold-content,
.inline-fold-wrapper.is-hover-revealed:not(.is-expanded) .inline-fold-content {
  animation: inline-fold-reveal 160ms ease-out;
}
@media (prefers-reduced-motion: reduce) {
  .inline-fold-wrapper.is-expanded .inline-fold-content,
  .inline-fold-wrapper.is-hover-revealed:not(.is-expanded) .inline-fold-content {
    animation: none;
  }
}

/* Each theme is its own class, so folds of different styleTypes can sit
   side by side in the same note — the old body[data-inline-capsule-style]
   attribute selector could only ever represent one theme globally, and
   in practice was never even applied to the body, so it did nothing. */

/* ===================== Ghost ===================== */
.inline-fold-theme-ghost {
  display: inline;
}
.inline-fold-theme-ghost .inline-fold-trigger {
  color: var(--text-muted);
  font-weight: 600;
  opacity: 0.8;
}
.inline-fold-theme-ghost:hover .inline-fold-trigger {
  color: var(--text-accent-hover);
  text-decoration: underline;
}
.inline-fold-theme-ghost .inline-fold-content {
  color: var(--text-normal);
  background-color: var(--background-modifier-form-field);
  padding: 2px 6px;
  border-radius: 4px;
}

/* ===================== Pill ===================== */
.inline-fold-theme-pill {
  display: inline-flex;
  align-items: center;
  vertical-align: baseline;
}
.inline-fold-theme-pill .inline-fold-trigger {
  background-color: var(--background-modifier-form-field);
  border: 1px solid var(--background-modifier-border);
  border-radius: 12px;
  padding: 1px 8px;
  color: var(--text-normal);
  font-size: 0.9em;
}
.inline-fold-theme-pill .inline-fold-content {
  background-color: var(--background-primary-alt);
  border: 1px solid var(--background-modifier-border);
  border-radius: 6px;
  padding: 2px 8px;
  color: var(--text-accent);
  font-size: 0.95em;
}

/* ===================== Bracket ===================== */
.inline-fold-theme-bracket .inline-fold-trigger {
  color: var(--text-warning);
  font-family: var(--font-monospace);
}
.inline-fold-theme-bracket .inline-fold-trigger::before {
  content: "[";
}
.inline-fold-theme-bracket .inline-fold-trigger::after {
  content: "]";
}
.inline-fold-theme-bracket .inline-fold-content {
  color: var(--text-success);
  font-family: var(--font-monospace);
  background-color: rgba(var(--interactive-accent-rgb), 0.12);
  padding: 2px 6px;
  border-radius: 4px;
}

/* ===================== Underline ===================== */
.inline-fold-theme-underline .inline-fold-trigger {
  color: var(--text-normal);
  border-bottom: 1px dotted var(--text-faint);
  cursor: help;
}
.inline-fold-theme-underline .inline-fold-content {
  color: var(--text-normal);
  border-bottom: 1px solid var(--text-accent);
}

/* ===================== Badge ===================== */
.inline-fold-theme-badge {
  display: inline-flex;
  align-items: center;
  vertical-align: middle;
}
.inline-fold-theme-badge .inline-fold-trigger {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 1.4em;
  height: 1.4em;
  padding: 0 5px;
  border-radius: 999px;
  background-color: var(--interactive-accent);
  color: var(--text-on-accent);
  font-size: 0.75em;
  font-weight: 600;
  line-height: 1;
}
.inline-fold-theme-badge .inline-fold-content {
  background-color: var(--background-modifier-hover);
  border-radius: 4px;
  padding: 1px 6px;
}

/* ===================== Custom ===================== */
/* Values come from CSS custom properties set per-instance in JS (see
   render/styleEngine.ts) rather than inline color/border/etc styles, so
   only these eight variables ever come from JS — everything else about
   how a "custom" fold looks still lives here. */
.inline-fold-theme-custom .inline-fold-trigger,
.inline-fold-theme-custom .inline-fold-content {
  color: var(--fold-text-color, var(--text-normal));
  background-color: var(--fold-bg-color, transparent);
  border-color: var(--fold-border-color, transparent);
  border-style: var(--fold-border-style, solid);
  border-width: var(--fold-border-width, 1px);
  border-radius: var(--fold-border-radius, 6px);
  padding: var(--fold-padding, 2px 8px);
  font-size: var(--fold-font-size, inherit);
}

```

## tsconfig.json

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "inlineSourceMap": true,
    "inlineSources": true,
    "module": "ESNext",
    "target": "ES2020",
    "allowJs": true,
    "noImplicitAny": true,
    "moduleResolution": "node",
    "importHelpers": true,
    "isolatedModules": true,
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "lib": ["DOM", "ES2020"]
  },
  "include": ["src/**/*.ts"]
}

```

## vitest.config.ts

```typescript
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    include: ["tests/**/*.test.ts"],
  },
});

```
