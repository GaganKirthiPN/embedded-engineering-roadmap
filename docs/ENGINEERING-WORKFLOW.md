# Engineering Workflow

## Git routine

1. Pull the latest default branch.
2. Create a focused branch for a feature or experiment.
3. Make small changes.
4. Build and run relevant tests.
5. Review the diff and remove generated files/secrets.
6. Commit with a meaningful message.
7. Push and open a pull request when useful.
8. Record the result and update documentation.

## Commit message examples

- `feat: add interrupt-driven UART receiver`
- `fix: handle circular buffer wraparound`
- `docs: explain STM32 timer configuration`
- `test: cover invalid protocol frames`
- `refactor: separate driver from application`

## Definition of done

- Requirements and assumptions are stated.
- Code builds with documented tool versions.
- Warnings are reviewed rather than hidden.
- Tests cover normal and failure cases.
- Hardware-specific claims have genuine evidence.
- README and relevant notes are updated.
- No secrets, private data or unlicensed material are committed.

## Experiment record

Record date, board revision, MCU, wiring, power conditions, firmware commit, compiler, tool versions, instruments, test procedure, observations, screenshots/logs and limitations.
