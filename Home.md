# incin

A machine learning framework that puts tensor shapes in the type system, so a
dimensionality bug is a compile error rather than a stack trace.

The [book](https://github.com/xupremix/incin/tree/master/docs/book) is the
primary documentation and is built from the repository, so it moves with the
code. This wiki holds longer-form notes on how individual subsystems work and
why they are built the way they are.

## Pages

- **[Backend conformance](Backend-Conformance)** -- what a capability row
  actually promises when it is read as the product it is, how the CPU oracle
  checks it, and the two limits a contributor hits when writing a fixture.

## Where else to look

- `docs/capabilities.md` -- the published capability table, generated from the
  registry rather than written by hand.
- `docs/book/src/backend_authoring.md` -- implementing a new backend.
- [Issues](https://github.com/xupremix/incin/issues) -- current work. The
  planning ledger under `docs/plan/` is the finished 0.1 record and is closed.
