<!-- BEGIN shared:node -->
## Package manager

- This project uses **pnpm** exclusively. NEVER use `npm`, `bun`, `yarn`,
  or any other package manager.
- Run CLI tools through `pnpm`. For linting, formatting and type checking,
  prefer the `package.json` scripts over hand-written equivalents: a script
  runs the tool with the options and configuration CI uses. NEVER use `npx`:
  where the name is not already installed it resolves and installs a remote
  package instead of failing, so a typo or a dependency someone dropped
  becomes a silent download. Run a project dependency with
  `pnpm exec <tool>`. Run a one-off that is deliberately not a dependency —
  a scaffolder, a utility a scheduled job reaches for — with
  `pnpm dlx <tool>@<version>`, naming an exact version and never a dist-tag:
  `@latest` pins nothing, so a scheduled run executes whatever was published
  since the last one.
- Install with the lockfile as the authority — CI runs
  `pnpm install --frozen-lockfile`, so a `package.json` change that never
  reached `pnpm-lock.yaml` fails there instead of resolving to something
  nobody chose.
- Do not add a dependency for something an existing dependency already
  provides, and do not add one without a stated reason.

## TypeScript

- Do not use `any`. Data crossing a boundary — a network response, a
  file, an environment variable, a third-party callback — enters as
  `unknown` and is validated or narrowed at that boundary, before
  anything downstream sees it.
- Do not suppress a TypeScript or Biome diagnostic — `@ts-expect-error`,
  `biome-ignore` — without a comment saying why the suppression is
  correct. Never `@ts-ignore`: it outlives the error it was written for
  and goes on hiding whatever appears on that line next, where
  `@ts-expect-error` fails once the error it names is gone.
- A suppression is not a substitute for a type. Where a rule here already
  names what to write instead — `unknown` and a narrowing, a discriminated
  union, the type a dependency already exports — write that. Suppressing
  the rule that forbids `any` still leaves an `any`, and a comment
  recording that the real type was inconvenient is not a reason. What
  makes one is a shape nobody here controls, or a test whose point is
  that the code under it does not type-check:

  ```ts
  // biome-ignore lint/suspicious/noExplicitAny: the vendor declares this
  // callback `any`; every value out of it is narrowed before use
  ```

- Never write a double assertion (`as unknown as T`). A single `as` still
  has to be plausible to the compiler; routing through `unknown` removes
  even that, so what is left asserts a relationship nothing checked. This
  binds the code you write — generated output belongs to whatever emits
  it, and editing it by hand is undone on the next run.
- Do not use non-null assertions (`!`) to satisfy the compiler. Narrow the
  value, or handle the absent case.
- Prefer discriminated unions over optional fields when a finite set of
  shapes is expected.
- Never interpolate a secret into a log line, an error message, or a
  serialized response.

## TLS key exchange

Where the code opens or accepts TLS connections:

- Connections between our own components use TLS 1.3 and only the hybrid
  key-exchange group X25519MLKEM768. Do not use pure ML-KEM.
- Servers accept only X25519MLKEM768. Clients connecting to our own
  components offer only X25519MLKEM768. Except for the internal-client
  exception below, only clients connecting to external services use the
  library's default groups. List each such external-service client and
  why it keeps the defaults in the repository's own
  `TLS key exchange settings` section. A pull request adding one adds it
  there in the same pull request.
- A server or a client connecting to our own components must explicitly
  set its groups: the library's default list includes classical groups.
- Set the key-exchange groups, TLS version and cipher suites in one
  place, named in the repository's own `TLS key exchange settings`
  section. Outside that place, code must not name a key-exchange group;
  tests are the exception.
- Tests check the negotiated group and check that a peer offering only
  X25519 is rejected.
- Split a configuration used for both our own components and an external
  service into two configurations: internal and external.
- Classify configurations by the roots they trust. A configuration that
  trusts our CA bundle or an anchor we received is internal. One that
  trusts only public roots (the library's bundled public roots or the OS
  trust store) is external. One that trusts both our CA bundle or a
  received anchor and public roots is internal: like every internal
  client, it uses TLS 1.3 and offers only X25519MLKEM768.
- An internal client whose key-exchange groups cannot be set stays as it
  is when its server accepts only X25519MLKEM768: the handshake can then
  only negotiate that group. List the client and the reason under the
  remaining exceptions in the repository's own
  `TLS key exchange settings` section.
- If that section does not exist yet, the first pull request that needs
  it to name the one place, list an external-service client or list an
  exception adds it.
<!-- END shared:node -->
