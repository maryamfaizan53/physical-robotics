# Research Notes

## Testing

Decision: Use pytest for testing.

Rationale: Pytest is a popular and well-supported Python testing framework.

Alternatives considered: unittest (Python's built-in testing framework).

## Performance Goals

Decision: Aim for 1000 requests per second.

Rationale: This is a reasonable performance goal for a backend API.

Alternatives considered: Less than 200ms p95.

## Constraints

Decision: Memory usage should be under 100MB.

Rationale: This constraint ensures the application can run on low-resource environments.

Alternatives considered: Offline-capable.

## Scale/Scope

Decision: Target 10,000 users.

Rationale: This is a reasonable target for the initial scale of the project.

Alternatives considered: Expected to be 1 million lines of code.