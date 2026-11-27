# How we used AI in M2

We used OpenAI Codex throughout M2. One area where it helped us a lot was the design of the user interface. We used it to explore how to arrange information on each screen, make the main actions easy to find and keep the layout consistent as users move through the app.

We also used Codex to review the structure of the project and clean up our Kotlin code. It helped us organise related parts of the code and simplify sections that were difficult to follow. When writing the documentation, we used it to organise our ideas and explain our decisions in clear English.

**One change we checked.** We kept the idea of showing a saved forecast after a failed refresh, but changed it so the forecast must match the date and hour of the activity. The Kotlin forecast tests and both Android tests for saved forecasts passed.
