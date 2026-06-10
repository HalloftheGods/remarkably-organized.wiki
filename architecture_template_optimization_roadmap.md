# Architecture: Template Optimization Roadmap

This document outlines the optimization strategy for streamlining page templates in the Remarkably Organized platform, minimizing rendering footprint for PDF exports (especially for e-ink devices like the reMarkable 2).

## Goal

The objective is to align all templates with the standards established in [architecture_template_standards.md](./architecture_template_standards.md), specifically:

- **Reducing Logic:** Moving heavy calculations or state derivation outside the template or simplifying them.
- **Simplifying Markup:** Abstracting complex repeated HTML into shared standard CSS utilities (`.field`, `.line`, `.checkbox`) or semantic atom components (e.g. `<Field>`).
- **Scoping Styles:** Removing inline styles and moving them to nested `lang="scss"` blocks.
- **Refactoring:** Converting large inline `{#each}` or complex conditionals into cleaner syntax.

Below is an automated ranking of templates by "Heaviness", calculated via a heuristic analyzing script lines, state derivation, conditionals, loops, and overall line count.

---

## 🛑 Phase 1: Heavy Templates (Score 50+)

These templates contain the most logic, derivations, loops, or complex markup. Optimizing these first will yield the greatest performance and memory improvements during PDF generation.

- **To-Do:**
  - Abstract repetitive elements into `<Field>` components.
  - Simplify `$derived` state and extract complex functions to helpers.
  - Remove unnecessary inline styles and use Tailwind `@apply`.

| Template                                 | Score   | Lines | Script | $derived | #each | #if | Components |
| ---------------------------------------- | ------- | ----- | ------ | -------- | ----- | --- | ---------- |
| AgendaDaySplit.template.svelte           | **193** | 238   | 60     | 17       | 7     | 5   | 0          |
| AgendaDay.template.svelte                | **126** | 149   | 47     | 10       | 4     | 3   | 2          |
| HabitsYear.template.svelte               | **123** | 308   | 33     | 9        | 4     | 3   | 2          |
| CalendarMonth.template.svelte            | **113** | 219   | 42     | 1        | 11    | 11  | 10         |
| NotesWeek.template.svelte                | **108** | 331   | 36     | 3        | 3     | 9   | 1          |
| AgendaWeek.template.svelte               | **100** | 170   | 44     | 5        | 5     | 2   | 3          |
| AgendaWeekTimebox.template.svelte        | **90**  | 127   | 41     | 4        | 4     | 4   | 1          |
| AgendaDayHighPerformance.template.svelte | **87**  | 171   | 31     | 5        | 6     | 1   | 0          |
| CoverPage.template.svelte                | **87**  | 333   | 31     | 1        | 1     | 8   | 1          |
| NotesDay.template.svelte                 | **86**  | 196   | 36     | 4        | 3     | 2   | 1          |
| ClientTracker.template.svelte            | **81**  | 291   | 12     | 4        | 3     | 7   | 4          |
| CollectionPages.template.svelte          | **80**  | 163   | 23     | 5        | 3     | 5   | 10         |
| LessonPlan.template.svelte               | **77**  | 136   | 21     | 2        | 9     | 7   | 4          |
| SprintPlanner.template.svelte            | **76**  | 338   | 12     | 2        | 3     | 7   | 7          |
| SideQuestTracker.template.svelte         | **75**  | 398   | 10     | 1        | 2     | 8   | 3          |
| AgendaDayMindful.template.svelte         | **74**  | 148   | 22     | 3        | 6     | 5   | 3          |
| CalendarYear.template.svelte             | **71**  | 93    | 52     | 0        | 2     | 3   | 2          |
| EnergyMatrix.template.svelte             | **66**  | 129   | 15     | 2        | 7     | 7   | 3          |
| DashboardPage.template.svelte            | **65**  | 248   | 15     | 1        | 4     | 6   | 0          |
| GradeTracker.template.svelte             | **64**  | 258   | 9      | 1        | 5     | 7   | 0          |
| DevotionalPage.template.svelte           | **58**  | 186   | 12     | 1        | 4     | 7   | 0          |
| GratitudePage.template.svelte            | **58**  | 192   | 12     | 1        | 4     | 7   | 1          |
| AgendaBiWeek.template.svelte             | **57**  | 109   | 23     | 3        | 4     | 0   | 2          |
| LearningTracker.template.svelte          | **57**  | 275   | 12     | 1        | 1     | 5   | 4          |
| CharacterSheet.template.svelte           | **56**  | 206   | 6      | 1        | 4     | 8   | 0          |
| GardenPlanner.template.svelte            | **56**  | 238   | 9      | 1        | 1     | 8   | 8          |
| WellnessJournal.template.svelte          | **56**  | 288   | 6      | 1        | 1     | 7   | 0          |
| NatalChart.template.svelte               | **52**  | 306   | 6      | 1        | 4     | 1   | 0          |
| LanguageLearning.template.svelte         | **51**  | 175   | 11     | 2        | 3     | 3   | 2          |

## 🟡 Phase 2: Medium Templates (Score 35 - 49)

These templates have a moderate amount of logic. They might contain a few loops or derivations that can be cleaned up, or structural markup that hasn't fully migrated to the latest Atomic Design patterns.

- **To-Do:**
  - Audit for adherence to `.planner.page` and `<Field>` atom standards.
  - Clean up orientation checks if they duplicate standard logic.

| Template                           | Score  | Lines | Script | $derived | #each | #if | Components |
| ---------------------------------- | ------ | ----- | ------ | -------- | ----- | --- | ---------- |
| CollectionIndex.template.svelte    | **49** | 76    | 22     | 3        | 1     | 1   | 0          |
| EventPlanner.template.svelte       | **48** | 146   | 11     | 2        | 3     | 3   | 4          |
| MealPlanner.template.svelte        | **48** | 97    | 14     | 2        | 1     | 6   | 4          |
| CalendarQuarter.template.svelte    | **47** | 80    | 29     | 0        | 2     | 3   | 3          |
| SessionLog.template.svelte         | **47** | 243   | 6      | 1        | 5     | 1   | 0          |
| PropertyListing.template.svelte    | **46** | 228   | 6      | 1        | 5     | 1   | 0          |
| AgendaDayExecutive.template.svelte | **44** | 76    | 18     | 2        | 1     | 3   | 3          |
| OverviewQuarter.template.svelte    | **44** | 70    | 27     | 0        | 2     | 3   | 2          |
| AgendaDayTimebox.template.svelte   | **43** | 88    | 18     | 2        | 1     | 2   | 3          |
| AgendaWeekFocus.template.svelte    | **43** | 110   | 14     | 2        | 3     | 1   | 0          |
| AssignmentTracker.template.svelte  | **43** | 173   | 9      | 1        | 1     | 5   | 5          |
| FutureLogYear.template.svelte      | **43** | 55    | 31     | 0        | 2     | 1   | 1          |
| MeetingMinutes.template.svelte     | **42** | 238   | 10     | 0        | 2     | 2   | 8          |
| StoicReflection.template.svelte    | **42** | 171   | 6      | 1        | 6     | 1   | 0          |
| ContentPlanner.template.svelte     | **40** | 203   | 6      | 0        | 1     | 6   | 0          |
| GoalsQuarter.template.svelte       | **40** | 57    | 30     | 0        | 1     | 1   | 2          |
| TarotDraw.template.svelte          | **39** | 198   | 6      | 1        | 3     | 1   | 0          |
| YearPage.template.svelte           | **39** | 91    | 15     | 1        | 1     | 4   | 8          |
| DayPage.template.svelte            | **38** | 90    | 16     | 1        | 1     | 3   | 10         |
| NotesQuarter.template.svelte       | **38** | 74    | 27     | 0        | 1     | 1   | 2          |
| NotesYear.template.svelte          | **38** | 58    | 26     | 0        | 2     | 1   | 0          |
| WeekPage.template.svelte           | **38** | 90    | 16     | 1        | 1     | 3   | 10         |
| AgendaWeekSplit.template.svelte    | **37** | 65    | 19     | 1        | 3     | 0   | 0          |
| MonthPage.template.svelte          | **37** | 83    | 16     | 1        | 1     | 3   | 10         |
| ProjectPlanner.template.svelte     | **37** | 81    | 12     | 1        | 3     | 3   | 4          |
| QuarterPage.template.svelte        | **37** | 79    | 16     | 1        | 1     | 3   | 10         |
| EisenhowerMatrix.template.svelte   | **36** | 182   | 10     | 0        | 4     | 0   | 5          |
| FinanceTracker.template.svelte     | **36** | 85    | 8      | 1        | 1     | 6   | 3          |
| TaskProgress.template.svelte       | **35** | 178   | 8      | 1        | 1     | 1   | 0          |

## 🟢 Phase 3: Simple Templates (Score < 35)

These templates are mostly structure and likely already perform well. They only need a quick pass to ensure full adherence to our style guidelines.

- **To-Do:**
  - Verify that no inline styles exist.
  - Ensure correct semantic markup (`<header>`, `<footer>`, etc.).

| Template                         | Score  | Lines | Script | $derived | #each | #if | Components |
| -------------------------------- | ------ | ----- | ------ | -------- | ----- | --- | ---------- |
| WordCountTracker.template.svelte | **34** | 132   | 6      | 1        | 4     | 1   | 0          |
| WorkoutLog.template.svelte       | **33** | 105   | 7      | 1        | 1     | 4   | 0          |
| OkrTracker.template.svelte       | **32** | 93    | 10     | 1        | 2     | 2   | 0          |
| MediaTracker.template.svelte     | **29** | 122   | 6      | 1        | 2     | 1   | 0          |
| TravelPlanner.template.svelte    | **28** | 99    | 9      | 1        | 2     | 0   | 6          |
| MeditationLog.template.svelte    | **25** | 85    | 6      | 0        | 5     | 0   | 4          |
| PetCare.template.svelte          | **25** | 61    | 8      | 1        | 3     | 0   | 4          |
| RecipeCard.template.svelte       | **25** | 134   | 6      | 0        | 3     | 0   | 2          |
| PomodoroTracker.template.svelte  | **24** | 128   | 5      | 0        | 2     | 1   | 0          |
| ReadingLog.template.svelte       | **21** | 44    | 6      | 1        | 2     | 1   | 0          |
| ChoreChart.template.svelte       | **20** | 53    | 7      | 0        | 1     | 3   | 1          |

---

_Note: The "Heaviness Score" is an automated heuristic used for prioritization. Actual optimization effort may vary upon manual inspection._
