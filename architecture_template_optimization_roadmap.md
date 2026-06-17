# Architecture: Template Optimization Roadmap

This document outlines the optimization strategy for streamlining page templates in the My Remarkably Organized Planner Wizard platform, minimizing rendering footprint for PDF exports (especially for e-ink devices like the reMarkable 2).

## Goal

The objective is to align all templates with the standards established in [architecture_template_standards.md](./architecture_template_standards.md), specifically:

- **Reducing Logic:** Moving heavy calculations or state derivation outside the template or simplifying them.
- **Simplifying Markup:** Abstracting complex repeated HTML into shared standard CSS utilities (`.field`, `.line`, `.checkbox`) or semantic atom components (e.g. `<Field>`).
- **Scoping Styles:** Removing inline styles and moving them to nested `lang="scss"` blocks.
- **Refactoring:** Converting large inline `{#each}` or complex conditionals into cleaner syntax.

Below is an automated ranking of templates by "Heaviness", calculated via a heuristic analyzing script lines, state derivation, conditionals, loops, and overall line count.

---

## ✅ Completed Optimizations

The following templates have been fully migrated to scoped SCSS, `@utility` shortcuts, `<Field>` atoms, and clean Svelte markup:

| Template          | Phase   | Key Changes                                               |
| ----------------- | ------- | --------------------------------------------------------- |
| AgendaDaySplit    | Phase 1 | SCSS block, shortcuts, `<Field>` atoms                    |
| AgendaWeek        | Phase 1 | SCSS block, semantic classes                              |
| AgendaDay         | Phase 1 | `<Field>`, `<RowInput>`, `<AgendaEvent>`, clean grid      |
| AgendaWeekTimebox | Phase 1 | SCSS block, `class:` directives, removed inline Tailwind  |
| HabitsYear        | Phase 1 | Shortcuts, view-mapping pattern                           |
| NotesDay          | Phase 1 | Full `@utility` shortcut migration                        |
| NotesWeek         | Phase 1 | Shortcuts, `@const` pattern                               |
| LessonPlan        | Phase 1 | `<Field>`, `<RowInput>`, shortcuts                        |
| CalendarMonth     | Phase 1 | SCSS block, semantic classes, removed inline Tailwind     |
| AgendaDayMindful  | Phase 1 | SCSS block, `class:` directives, shortcut utilities       |
| GoalsQuarter      | Phase 1 | SCSS block, `class:landscape` directive                   |
| EnergyMatrix      | Phase 1 | SCSS block, quadrant data extraction, reduced duplication |
| CharacterSheet    | Phase 2 | SCSS block, `<Field>` atoms                               |
| NatalChart        | Phase 1 | SCSS block, ledger pattern                                |
| ChoreChart        | Phase 3 | SCSS block, `<Field>`, `<Checkbox>`                       |

---

## 🛑 Phase 1: Heavy Templates (Score 50+)

These templates contain the most logic, derivations, loops, or complex markup. Optimizing these first will yield the greatest performance and memory improvements during PDF generation.

- **To-Do:**
  - Abstract repetitive elements into `<Field>` components.
  - Simplify `$derived` state and extract complex functions to helpers.
  - Remove unnecessary inline styles and use Tailwind `@apply`.

| Template                         | Score  | Lines | Script | $derived | #each | #if | Components |
| -------------------------------- | ------ | ----- | ------ | -------- | ----- | --- | ---------- |
| CollectionPages.template.svelte  | **81** | 165   | 23     | 5        | 3     | 5   | 10         |
| CoverPage.template.svelte        | **76** | 301   | 18     | 2        | 1     | 8   | 1          |
| ClientTracker.template.svelte    | **73** | 208   | 12     | 4        | 3     | 7   | 4          |
| CalendarYear.template.svelte     | **71** | 93    | 52     | 0        | 2     | 3   | 2          |
| QuarterPage.template.svelte      | **70** | 80    | 24     | 6        | 1     | 3   | 10         |
| AgendaBiWeek.template.svelte     | **69** | 82    | 30     | 5        | 3     | 0   | 4          |
| CalendarQuarter.template.svelte  | **67** | 93    | 43     | 1        | 2     | 3   | 3          |
| GradeTracker.template.svelte     | **67** | 276   | 10     | 1        | 5     | 7   | 9          |
| SprintPlanner.template.svelte    | **66** | 215   | 14     | 2        | 3     | 7   | 7          |
| DashboardPage.template.svelte    | **65** | 247   | 15     | 1        | 4     | 6   | 0          |
| DevotionalPage.template.svelte   | **60** | 201   | 13     | 1        | 4     | 7   | 7          |
| GratitudePage.template.svelte    | **60** | 201   | 13     | 1        | 4     | 7   | 5          |
| SideQuestTracker.template.svelte | **60** | 253   | 10     | 1        | 2     | 8   | 3          |
| GardenPlanner.template.svelte    | **57** | 243   | 10     | 1        | 1     | 8   | 14         |
| LanguageLearning.template.svelte | **53** | 184   | 13     | 2        | 3     | 3   | 6          |
| MonthPage.template.svelte        | **50** | 85    | 18     | 3        | 1     | 3   | 10         |

## 🟡 Phase 2: Medium Templates (Score 35 - 49)

These templates have a moderate amount of logic. They might contain a few loops or derivations that can be cleaned up, or structural markup that hasn't fully migrated to the latest Atomic Design patterns.

- **To-Do:**
  - Audit for adherence to `.planner.page` and `<Field>` atom standards.
  - Clean up orientation checks if they duplicate standard logic.

| Template                                 | Score  | Lines | Script | $derived | #each | #if | Components |
| ---------------------------------------- | ------ | ----- | ------ | -------- | ----- | --- | ---------- |
| CollectionIndex.template.svelte          | **48** | 74    | 22     | 3        | 1     | 1   | 0          |
| LearningTracker.template.svelte          | **48** | 189   | 12     | 1        | 1     | 5   | 4          |
| StoicReflection.template.svelte          | **48** | 180   | 18     | 0        | 6     | 0   | 6          |
| NotesYear.template.svelte                | **47** | 72    | 29     | 1        | 2     | 1   | 1          |
| OverviewQuarter.template.svelte          | **44** | 70    | 27     | 0        | 2     | 3   | 2          |
| FutureLogYear.template.svelte            | **43** | 57    | 31     | 0        | 1     | 2   | 2          |
| AgendaDayHighPerformance.template.svelte | **39** | 118   | 16     | 1        | 3     | 0   | 8          |
| SessionLog.template.svelte               | **39** | 211   | 8      | 0        | 5     | 0   | 8          |
| YearPage.template.svelte                 | **39** | 91    | 15     | 1        | 1     | 4   | 8          |
| AgendaWeekSplit.template.svelte          | **38** | 66    | 20     | 1        | 3     | 0   | 1          |
| DayPage.template.svelte                  | **38** | 90    | 16     | 1        | 1     | 3   | 10         |
| WeekPage.template.svelte                 | **38** | 90    | 16     | 1        | 1     | 3   | 10         |
| WellnessJournal.template.svelte          | **38** | 107   | 6      | 1        | 1     | 7   | 0          |
| NotesQuarter.template.svelte             | **37** | 59    | 27     | 0        | 1     | 1   | 2          |
| PropertyListing.template.svelte          | **37** | 190   | 8      | 0        | 5     | 0   | 11         |
| EventPlanner.template.svelte             | **36** | 144   | 11     | 1        | 3     | 0   | 9          |
| AgendaWeekFocus.template.svelte          | **35** | 103   | 14     | 1        | 3     | 0   | 2          |

## 🟢 Phase 3: Simple Templates (Score < 35)

These templates are mostly structure and likely already perform well. They only need a quick pass to ensure full adherence to our style guidelines.

- **To-Do:**
  - Verify that no inline styles exist.
  - Ensure correct semantic markup (`<header>`, `<footer>`, etc.).

| Template                           | Score  | Lines | Script | $derived | #each | #if | Components |
| ---------------------------------- | ------ | ----- | ------ | -------- | ----- | --- | ---------- |
| EisenhowerMatrix.template.svelte   | **34** | 115   | 9      | 1        | 4     | 0   | 13         |
| MealPlanner.template.svelte        | **34** | 88    | 13     | 2        | 1     | 0   | 10         |
| MeditationLog.template.svelte      | **34** | 163   | 8      | 0        | 5     | 0   | 6          |
| AgendaDayTimebox.template.svelte   | **33** | 88    | 17     | 1        | 1     | 0   | 5          |
| WordCountTracker.template.svelte   | **33** | 179   | 7      | 0        | 4     | 0   | 9          |
| AgendaDayExecutive.template.svelte | **31** | 74    | 19     | 1        | 0     | 0   | 7          |
| TaskProgress.template.svelte       | **31** | 119   | 10     | 1        | 1     | 1   | 2          |
| TarotDraw.template.svelte          | **30** | 161   | 8      | 0        | 3     | 0   | 5          |
| PomodoroTracker.template.svelte    | **29** | 115   | 8      | 1        | 2     | 0   | 5          |
| ProjectPlanner.template.svelte     | **27** | 88    | 12     | 0        | 3     | 0   | 12         |
| TravelPlanner.template.svelte      | **27** | 103   | 8      | 1        | 2     | 0   | 7          |
| OkrTracker.template.svelte         | **25** | 86    | 12     | 0        | 2     | 0   | 4          |
| MeetingMinutes.template.svelte     | **23** | 81    | 11     | 0        | 2     | 0   | 10         |
| RecipeCard.template.svelte         | **23** | 88    | 8      | 0        | 3     | 0   | 6          |
| WorkoutLog.template.svelte         | **23** | 60    | 11     | 0        | 3     | 0   | 5          |
| MediaTracker.template.svelte       | **22** | 105   | 7      | 0        | 2     | 0   | 3          |
| PetCare.template.svelte            | **21** | 66    | 8      | 0        | 3     | 0   | 7          |
| ReadingLog.template.svelte         | **21** | 102   | 7      | 0        | 2     | 0   | 3          |
| FinanceTracker.template.svelte     | **20** | 86    | 9      | 0        | 1     | 0   | 16         |
| AssignmentTracker.template.svelte  | **19** | 76    | 9      | 0        | 1     | 0   | 14         |
| ContentPlanner.template.svelte     | **19** | 78    | 9      | 0        | 1     | 0   | 14         |

---

_Note: The "Heaviness Score" is an automated heuristic used for prioritization. Actual optimization effort may vary upon manual inspection._
