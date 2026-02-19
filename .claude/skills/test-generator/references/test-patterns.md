# Test Patterns and Best Practices

## Unit Test Patterns

### Arrange-Act-Assert (AAA)
```
// Arrange: Set up test data and conditions
// Act: Execute the function under test
// Assert: Verify the expected outcome
```

### Given-When-Then (BDD)
```
describe("Calculator", () => {
  it("should add two numbers", () => {
    // Given
    const calc = new Calculator();
    // When
    const result = calc.add(2, 3);
    // Then
    expect(result).toBe(5);
  });
});
```

## Edge Case Strategies

- **Boundary values:** 0, 1, -1, MAX_INT, MIN_INT, empty string, null, undefined
- **Collections:** empty array, single item, many items, duplicate items
- **Strings:** empty, whitespace only, very long, special characters, unicode
- **Numbers:** zero, negative, decimal, NaN, Infinity
- **Dates:** epoch, far future, DST transitions, time zones

## Mocking Patterns

- **Function mocks:** Replace dependencies with controlled returns
- **Module mocks:** Replace entire modules
- **Spy/stub:** Track calls without replacing behavior
- **When to mock vs real:** Mock external services, use real for pure functions
- **Common mock targets:** File system, HTTP calls, database, time/dates

## Integration Test Patterns

- **API endpoint tests:** HTTP client -> endpoint -> validate response
- **Database tests:** setup -> operate -> verify -> teardown
- **Service interaction tests:** Mock external APIs, verify calls

## Naming Conventions

- Describe what is being tested and the expected behavior
- Format: `test_function_name_when_condition_then_expected`
- Alternative: `should return X when given Y`
- Group related tests with describe/context blocks

## Coverage Targets

- Aim for 80%+ line coverage on critical paths
- 100% coverage on utility/helper functions
- Do not chase 100% overall - focus on value
- Always cover error paths and edge cases

## Framework-Specific Patterns

### Jest (JavaScript/TypeScript)
- Structure: describe/it/expect
- Mocking: jest.mock(), jest.fn(), jest.spyOn()
- Lifecycle: beforeEach/afterEach, beforeAll/afterAll
- Async: async/await in test functions, resolves/rejects matchers

### Pytest (Python)
- Structure: def test_*, classes with Test prefix
- Fixtures: @pytest.fixture for setup/teardown
- Parametrize: @pytest.mark.parametrize for table-driven tests
- Mocking: monkeypatch, unittest.mock.patch

### Go testing
- Structure: func TestX(t *testing.T)
- Table-driven tests: slice of test cases with loop
- Subtests: t.Run("case name", func(t *testing.T) {...})
- Mocking: interfaces + mock implementations

### JUnit (Java)
- Structure: @Test annotated methods
- Lifecycle: @BeforeEach, @AfterEach
- Assertions: Assertions.assertEquals, assertTrue, assertThrows
- Mocking: Mockito.mock(), when().thenReturn()
