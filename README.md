# Azimuth

What can I see tonight, when should I look, and is there a darker spot nearby?

**Status — design stage.** This is a specification for a beginner-friendly stargazing planner. No live service is available yet.

The first version should work without an account. Choose a location and local date, then see a short list of objects with viewing windows and directions. A later map could compare nearby sites by distance and light pollution.

- [First observing session](docs/first-session.md)
- [Proposed service contract](api/tonight.md)
- [Validation plan](tests/validation.md)

I’m considering Next.js and TypeScript for the interface, Python and FastAPI for astronomy calculations, and PostgreSQL with PostGIS for site searches. Hosting can wait until the calculations are reliable.
