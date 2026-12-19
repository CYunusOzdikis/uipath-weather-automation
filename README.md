# Weather Lookup Automation | UiPath

An interactive RPA portfolio project that accepts a city name, searches Google for its weather, extracts the displayed temperature, and presents the result to the user.

**Technologies:** UiPath Studio · UI Automation · Google Chrome · Visual Basic expressions · Dynamic selectors

## Business use case

This project demonstrates a reusable browser automation pattern: accept user input, build a dynamic search query, validate the availability of a web element, retrieve a value, and return a readable result. The same pattern can be applied to other structured browser-based information retrieval tasks.

## Workflow

```mermaid
flowchart TD
    A[Enter city name] --> B{Input is empty?}
    B -- Yes --> C[Display input warning]
    B -- No --> D[Build city weather query]
    D --> E[Open Chrome and search Google]
    E --> F{Weather card found?}
    F -- Yes --> G[Extract temperature]
    G --> H[Display result and log success]
    F -- No --> I[Log warning and display no-result message]
```

## Key features

- Dynamic city input through a UiPath Input Dialog.
- Input validation to avoid blank searches.
- Browser automation using Use Application/Browser and Type Into.
- Check App State to detect whether the weather card appears within 10 seconds.
- Get Text to retrieve the displayed temperature.
- User-facing messages and activity logs for success, missing input, and unavailable results.

The original activity names and user-facing messages are in Turkish.

## Example scenarios

These scenarios show the intended behavior; they are not recorded live test results.

| Input | Expected behavior |
| --- | --- |
| Ankara | Search for `Ankara hava durumu` and display the temperature if available. |
| Istanbul | Build a new query for the requested city instead of a fixed city. |
| Empty input | Display a warning and stop before opening the browser. |
| Unavailable weather card | Display a no-result warning and log the event. |

The output is formatted as `<city> için güncel sıcaklık: <temperature>°C` using the value read from the web page.

## Selectors

| Element | Target |
| --- | --- |
| Search input | `APjFqb` |
| Weather card | `wob_loc` |
| Temperature | `wob_tm` |

In the public version, browser-title selectors use `*Google*` rather than a captured Izmir search title. The weather-card selector uses its element ID without a locale-specific accessible-name constraint. Captured screenshots, local Object Repository artifacts and their XAML references were excluded for privacy; the existing inline selector definitions remain.

## Getting started

1. Clone or download the repository.
2. Open `project.json` in UiPath Studio on Windows.
3. Restore the project dependencies: UiPath System Activities and UI Automation Activities.
4. Install or enable the UiPath extension for Google Chrome if required by your environment.
5. Open `Main.xaml` and inspect the browser and three target activities. Re-indicate the targets inside Studio if selector validation requires it.
6. Use a test browser session configured for Turkish search results and Celsius, run the workflow, and enter a city name.
7. Test a second city and an empty input; inspect the log messages.

## Project structure

```text
.
├── Main.xaml
├── project.json
├── project.uiproj
├── entry-points.json
├── README.md
└── .gitignore
```

## Limitations and validation

- This is a learning and portfolio project, not an official weather API integration.
- Google search elements and page structure can change, so selectors may need to be repaired.
- The workflow assumes the displayed temperature is in Celsius and does not independently verify the unit.
- Consent dialogs, browser restrictions, and unavailable weather cards may require additional handling.
- The exported XAML and project metadata were checked for XML and JSON validity. The revised selectors have not been tested end-to-end in UiPath Studio or Chrome.
- Local caches and captured browser screenshots were excluded from this public version.

## Author

Cahit Yunus Özdikiş
