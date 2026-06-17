# Architecture: Atomic Design Migration Tracker

This document tracks the progress of migrating our page templates to the strict Atomic Design pattern established in `architecture_template_standards.md`.

## The Standard

Templates must serve exclusively as layout composers.

- **NO RAW HTML** (`div`, `header`, `span`, etc.) in `.template.svelte` files.
- Use `PlannerPage` and `PlannerHeader` for root layout boundaries.
- Extract complex inner logic (grids, repetitive quadrants, ledger columns) into reusable `Organisms` and `Molecules`.
- Avoid complex inline tailwind logic at the template level; keep it in the lower-level atoms/molecules or global `.planner.page` CSS.

## Migration Checklist

- [ ] AgendaBiWeek
- [ ] AgendaDay
- [ ] AgendaDayExecutive
- [ ] AgendaDayHighPerformance
- [ ] AgendaDayMindful
- [ ] AgendaDaySplit
- [ ] AgendaDayTimebox
- [ ] AgendaWeek
- [ ] AgendaWeekFocus
- [ ] AgendaWeekSplit
- [ ] AgendaWeekTimebox
- [ ] AssignmentTracker
- [ ] CalendarMonth
- [ ] CalendarQuarter
- [ ] CalendarYear
- [ ] CharacterSheet
- [ ] ChoreChart
- [x] ClientTracker (Migrated to `LedgerGrid` organism)
- [ ] CollectionIndex
- [ ] CollectionPages
- [ ] ContentPlanner
- [ ] CoverPage
- [ ] DashboardPage
- [ ] DayPage
- [ ] DevotionalPage
- [ ] DisabledPageFallback
- [x] EisenhowerMatrix (Migrated to `MatrixQuadrant` molecule)
- [ ] EnergyMatrix
- [ ] EventPlanner
- [ ] FinanceTracker
- [ ] FutureLogYear
- [ ] GardenPlanner
- [ ] GoalsQuarter
- [ ] GradeTracker
- [ ] GratitudePage
- [ ] HabitsYear
- [ ] LanguageLearning
- [ ] LearningTracker
- [ ] LessonPlan
- [ ] LicensingLegalPage
- [ ] LicensingPage
- [ ] MealPlanner
- [ ] MediaTracker
- [ ] MeditationLog
- [ ] MeetingMinutes
- [ ] MonthPage
- [ ] NatalChart
- [ ] NotesDay
- [ ] NotesQuarter
- [x] NotesWeek (Migrated to `WeeklyDayCard` molecule)
- [ ] NotesYear
- [ ] OkrTracker
- [ ] OverviewQuarter
- [ ] PetCare
- [ ] PomodoroTracker
- [ ] ProjectPlanner
- [ ] PropertyListing
- [ ] QuarterPage
- [ ] ReadingLog
- [ ] RecipeCard
- [ ] SessionLog
- [ ] SideQuestTracker
- [ ] SprintPlanner
- [ ] StoicReflection
- [ ] TarotDraw
- [ ] TaskProgress
- [ ] TravelPlanner
- [ ] WeekPage
- [ ] WellnessJournal
- [ ] WordCountTracker
- [ ] WorkoutLog
- [ ] YearPage
