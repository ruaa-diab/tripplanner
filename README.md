# Ruaa Planner

An Android checklist for getting ready for a trip, written in Java. You add what's left to do (book flights, pack, find a hotel), give it a category, a priority and a due date, and tick things off as you go.

[Watch the demo](https://drive.google.com/file/d/1AriWdFtWWbTnWh3dodKonSuCo2InTkDq/view?usp=sharing)

- Add, edit, complete and delete tasks
- Switch between what's left and what's done
- Colors for high, medium and low priority
- Works offline: tasks are saved on the phone as JSON, using SharedPreferences and Gson

## How it's organized

| File | What it does |
|---|---|
| `MainActivity` | the list and the filter |
| `AddTaskActivity`, `EditTaskActivity` | the forms, with a date picker |
| `TaskAdapter`, `TaskViewHolder` | show the tasks in a RecyclerView |
| `Task` | one task |

## Running it

Open the project in Android Studio and run it on an emulator or a phone with Android 7.0 or newer.

I made it while learning Android at university. If I continued it, I'd move the tasks from SharedPreferences to a Room database and support more than one trip.
