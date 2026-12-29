# Kotlinmailer

Keep the common Kotlin Multiplatform mail API dependency-light and portable.
Put transport logic in its protocol module under `packages/`.

- For public API changes use explicit API mode, run `./gradlew apiDump`
  and commit the updated API files. Add behavior tests in `commonTest`
  where possible. Finish with `./gradlew check`.
- Document public APIs with KDoc. Update the relevant [Writerside topic](docs/Writerside)
  for user-visible changes. Keep user documentation in Writerside and the
  [readme](readme.md). Use short comments only for non-obvious code.
- Keep summaries, design notes and architecture writeups out of the tree.
  Explain the work in the conversation or pull request.
