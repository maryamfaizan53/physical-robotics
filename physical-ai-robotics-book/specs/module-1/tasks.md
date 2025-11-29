# Tasks: Module 1

**Input**: Design documents from `/specs/module-1/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: The examples below include test tasks. Tests are OPTIONAL - only include them if explicitly requested in the feature specification.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create project structure per implementation plan
- [ ] T002 Initialize Python project with rclpy dependencies
- [ ] T003 [P] Configure linting and formatting tools

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

Examples of foundational tasks (adjust based on your project):

- [ ] T004 Setup the ROS 2 environment
- [ ] T005 [P] Implement basic ROS 2 communication (publisher/subscriber)
- [ ] T006 [P] Setup pytest for ROS 2
- [ ] T007 Create base ROS 2 nodes
- [ ] T008 Configure error handling and logging infrastructure
- [ ] T009 Setup environment configuration management

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Create a Simple Publisher (Priority: P1) 🎯 MVP

**Goal**: Create a ROS 2 publisher node that publishes a simple message.

**Independent Test**: Verify the publisher node publishes messages on a specific topic.

### Tests for User Story 1 (OPTIONAL - only if tests requested) ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T010 [P] [US1] Contract test for the publisher node in tests/contract/test_publisher.py
- [ ] T011 [P] [US1] Integration test for the publisher node in tests/integration/test_publisher.py

### Implementation for User Story 1

- [ ] T012 [P] [US1] Create a publisher node in src/publisher_node.py
- [ ] T013 [US1] Implement the message publishing logic in src/publisher_node.py
- [ ] T014 [US1] Add validation and error handling to the publisher node
- [ ] T015 [US1] Add logging for publisher node operations

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - Create a Simple Subscriber (Priority: P2)

**Goal**: Create a ROS 2 subscriber node that subscribes to the topic published by the publisher node.

**Independent Test**: Verify the subscriber node receives messages from the publisher node.

### Tests for User Story 2 (OPTIONAL - only if tests requested) ⚠️

- [ ] T016 [P] [US2] Contract test for the subscriber node in tests/contract/test_subscriber.py
- [ ] T017 [P] [US2] Integration test for the subscriber node in tests/integration/test_subscriber.py

### Implementation for User Story 2

- [ ] T018 [P] [US2] Create a subscriber node in src/subscriber_node.py
- [ ] T019 [US2] Implement the message receiving logic in src/subscriber_node.py
- [ ] T020 [US2] Add validation and error handling to the subscriber node
- [ ] T021 [US2] Integrate with User Story 1 components (if needed)

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - Integrate Publisher and Subscriber (Priority: P3)

**Goal**: Integrate the publisher and subscriber nodes to communicate with each other.

**Independent Test**: Verify the end-to-end communication between the publisher and subscriber nodes.

### Tests for User Story 3 (OPTIONAL - only if tests requested) ⚠️

- [ ] T022 [P] [US3] Contract test for the integrated system in tests/contract/test_integration.py
- [ ] T023 [P] [US3] Integration test for the integrated system in tests/integration/test_integration.py

### Implementation for User Story 3

- [ ] T024 [P] [US3] Configure the publisher and subscriber nodes to communicate with each other
- [ ] T025 [US3] Implement the message routing logic
- [ ] T026 [US3] Deploy and test the integrated system

**Checkpoint**: All user stories should now be independently functional

---

[Add more user story phases as needed, following the same pattern]

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] TXXX [P] Documentation updates in docs/
- [ ] TXXX Code cleanup and refactoring
- [ ] TXXX Performance optimization across all stories
- [ ] TXXX [P] Additional unit tests (if requested) in tests/unit/
- [ ] TXXX Security hardening
- [ ] TXXX Run quickstart.md validation

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
 - User stories can then proceed in parallel (if staffed)
 - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable

### Within Each User Story

- Tests (if included) MUST be written and FAIL before implementation
- Models before services
- Services before endpoints
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together (if tests requested):
Task: "Contract test for the publisher node in tests/contract/test_publisher.py"
Task: "Integration test for the publisher node in tests/integration/test_publisher.py"

# Launch all models for User Story 1 together:
Task: "Create a publisher node in src/publisher_node.py"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
 - Developer A: User Story 1
 - Developer B: User Story 2
 - Developer C: User Story 3
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
