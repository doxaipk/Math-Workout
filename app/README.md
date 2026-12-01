# App

The client app: one single-page app for web and mobile.

Empty until a stack is chosen (see [`../docs/decisions.md`](../docs/decisions.md)).
Until then the rule is plain HTML, CSS and JavaScript with no build step.

Planned layout once code starts (adjust to the chosen stack):
- `assets/`: icons, images, fonts
- screens: Home, Settings, Test sheet (see [`../docs/screens.md`](../docs/screens.md))
- storage: per-user progress on the device, synced across tabs
- engine: progress rules ([`../docs/progress-rules.md`](../docs/progress-rules.md)) and
  question picking from `../content/`
