# Lightship skills

Use the [OpenTelemetry setup skill](skills/otlp-setup/SKILL.md) to configure your app to send traces to [Lightship](https://app.lightship.sh/).

1. [Open trace setup](https://app.lightship.sh/app/onboarding#telemetry) to get your OTLP endpoint and an API key with `ingestion:write`.
2. Set `LIGHTSHIP_API_KEY` in your app’s environment. Keep the key out of prompts and source files.
3. Copy the setup prompt into your coding agent, run one session in your app, and check Lightship for the first trace.
