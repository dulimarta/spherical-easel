# The Tour Engine

Guided tours are split across three files. The menu, tour definitions, and runtime behavior each have a separate role, which makes it easier to add tours and maintain the tour system.

- <span class="file">UITour.vue</span> displays the tour menu, search field, and completion marks. When a user selects a tour, it calls the tour engine.
- <span class="file">tourFunctions.ts</span> lists the available tours and defines each tour’s steps, highlighted elements, translation keys, and completion conditions.
- <span class="file">tourEngine.ts</span> is the Pinia store that searches tours, starts Driver.js, handles step advancement, and records completion.

## Driver.js and the Tour Engine

[Driver.js](https://driverjs.com/) is the library that displays the tour overlay. It highlights an element on the page and shows a popover with a title, description, and navigation controls.

The project builds on Driver.js by defining each tour in <span class="file">tourFunctions.ts</span>. A tour is an ordered list of steps. Each step identifies the page element to highlight, provides translation keys for its text, and can include a <span class="variable">waitFor</span> condition that determines when the user has completed the step.

The <span class="file">tourEngine.ts</span> Pinia store connects those definitions to Driver.js. It creates the Driver.js steps, starts and stops tours, tracks the current step, and runs each step’s wait condition when the step is highlighted. When a wait condition is met, the engine advances Driver.js to the next step. The engine also cleans up active watchers or event listeners when a step ends.

The <span class="file">UITour.vue</span> component provides the tour menu and starts tours through the store. This keeps the app’s tour content and completion rules in the tour definitions, while the engine manages Driver.js and the shared tour lifecycle.

## How a Tour Runs

1. The tour menu in <span class="file">UITour.vue</span> displays the tours. As the user types, it calls <span class="method">searchTours()</span> to update the search query.

2. When the user selects a tour, <span class="method">selectTour(tourId)</span> looks up its steps in <span class="variable">tourDefinitions</span>. If the ID is unknown, the engine logs a warning and stops.

3. The engine passes the selected steps to <span class="method">startTour()</span>. This prepares the current tour, builds the Driver.js steps, and starts Driver.js.

4. When Driver.js highlights a step, its <span class="method">onHighlighted()</span> callback records the current step, resets the advancement guard, and cleans up the previous step’s wait condition.

5. If the step defines a <span class="variable">waitFor</span> function, the engine calls it with the SE store, a callback for natural advancement, and the highlighted element. The wait condition decides when the user has completed the step. It can return a cleanup function.

6. A satisfied <span class="variable">waitFor</span> condition advances the tour naturally. Clicking Driver.js’s Next button also advances, but counts as a manual skip. The engine prevents duplicate advancement and does not mark a manually skipped tour as completed.

7. When the final step is completed naturally, <span class="method">saveTourCompletion()</span> updates the completion state and saves a timestamp to the signed-in user’s Firestore record. When Driver.js closes, the engine cleans up the active step’s wait condition.

## Adding a Tour

A tour uses one ID across three places: the tour list, tour definitions, and translation messages.

1. Add the tour ID and translated button label to the `tours` array in `src/components/tourFunctions.ts`. For example:

   ```ts
   { id: "createMidpoint", labelKey: "tours.createMidpoint.label" },
   ```

2. Add an entry with the same ID to `tourDefinitions` in `tourFunctions.ts`. Each step specifies an `element` selector, a `titleKey`, a `descriptionKey`, and, when needed, a `waitFor` condition. For example:

   ```ts
   createMidpoint: [
     {
       element: '[data-tour="ta-tools"]',
       titleKey: "tours.createMidpoint.steps.1.title",
       descriptionKey: "tours.createMidpoint.steps.1.description",
       waitFor: clickOrAdvanceIfActive('[data-tour="ta-tools"]'),
     },
     {
       element: "#sphereContainer",
       titleKey: "tours.createMidpoint.steps.2.title",
       descriptionKey: "tours.createMidpoint.steps.2.description",
       waitFor: pointCreated(),
     },
   ],
   ```

   - `element` specifies which element to highlight.
   - `titleKey` and `descriptionKey` specify the popup text.
   - `waitFor` determines when the step is finished.

3. Add the button label, step titles, and descriptions to the English `i18n` block in `src/components/UITour.vue`. Keep the message paths consistent with the keys used in the tour definition. For example:

   ```json
   "createMidpoint": {
     "label": "Create a Midpoint",
     "steps": {
       "1": {
         "title": "Tools Category",
         "description": "Open the Tools category."
       },
       "2": {
         "title": "Sphere Canvas",
         "description": "Click two points to place a midpoint."
       }
     }
   }
   ```

4. Use an existing `waitFor` condition when it matches the step. For a new condition, define what counts as completion. If it installs a watcher, timer, or event listener, return a cleanup function to remove it when the step ends.

Both `tourFunctions.ts` and `UITour.vue` have a commented-out example called `create_Demo` that you can copy.

The tour engine handles the shared lifecycle, so adding a standard tour usually requires changes to the tour list, definitions, and translation messages.

After adding the tour, run the app, open `/tutorial`, and test it. Try incorrect clicks too, to make sure the tour waits instead of moving on. The Tour Documentation lists the ready-made `waitFor` functions, the `data-tour` names, how to write your own `waitFor`, and a worked example.


## Choosing Element Targets

Each tour step’s `element` value is a CSS selector that Driver.js uses to find and highlight an element. Before using a selector, make sure it matches an element in the application.

The interface already uses `data-tour` attributes for many tool buttons, tabs, and groups. For example, `[data-tour="bu-point"]` targets the point tool button. A selector such as `#sphereContainer` targets an element by its HTML `id`.

If a selector does not match an element, Driver.js cannot reliably highlight the intended target, and a click-based `waitFor` condition may not be able to listen for a click. Check the selector in the component that renders the target.



## Troubleshooting

- **The target is not highlighted:** Check that the selector is valid and that the target element is present when the step starts. For a `data-tour` selector, check the matching attribute in the component template.
- **A click step does not advance:** Confirm that the `waitFor` selector matches the highlighted target and that the target receives the click.
- **A tool or group step advances unexpectedly:** Check the active-state logic in `clickOrAdvanceIfActive`. Group active states can be inconsistent, so verify the group’s rendered classes and attributes.
- **A geometry step does not advance:** Confirm that the correct object collection is being watched and that the expected object is created after the step begins.
- **The popover shows a translation key instead of text:** Check that the tour ID, step number, and `titleKey` or `descriptionKey` exactly match the messages in the `<i18n locale="en">` block.
- **A step advances more than once or keeps reacting after the tour closes:** Make sure the wait condition returns cleanup for each watcher or event listener it creates.


