# Testing in Hydra

Hydra maintains a comprehensive test suite to ensure correctness and parity across all language implementations. Testing is organized into two categories: the **common test suite** (shared across all implementations) and **language-specific tests**.

The common test suite (`hydra.test.testSuite`) is designed to run identically in each Hydra implementation. **Passing all test cases in the common test suite is the criterion for a true Hydra implementation**, ensuring that all implementations behave identically and can interoperate in heterogeneous environments.

## Prerequisites

**To run tests**, you need:
- Hydra built locally (see main [README](https://github.com/CategoricalData/hydra))
- For Haskell: Stack installed
- For Java: JDK 11+ and Gradle
- For Python: Python 3.7+ and pytest

**This guide is for:**
- Contributors adding new tests to the common suite
- Developers implementing new language backends
- Anyone debugging test failures

**See also:**
- [Test Suite Architecture](../docs/src/test-suite-architecture.md) - Detailed architecture of the test kernel and module structure
- [Implementation](Implementation.md#the-bootstrap-process) - How tests are code-generated
- [Concepts](Concepts.md#computation) - Understanding Flow and primitives

## Common Test Suite

The common test suite is part of Hydra's "test kernel" and is written in the Hydra DSL at [Hydra/Sources/Test](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test). Like the rest of Hydra's kernel, these test definitions are code-generated into Haskell, Java, and Python using Hydra's own coders.

### Kernel Tests vs Generation Tests

Hydra distinguishes between two types of tests in `src/gen-test/`:

**Kernel tests** validate core Hydra functionality:
- Test definitions written in DSL at `Hydra/Sources/Test/`
- Generated using `writeHaskell "src/gen-test/haskell" allModules baseTestModules`
- Validate primitives, type checking, reduction, inference, etc.
- Run via language test frameworks (HSpec, JUnit, pytest)
- Convenience script: `./bin/update-kernel-tests.sh`

**Generation tests** verify code generation to target languages:
- Test the language-specific coders and code generators
- Generated using language-specific test generators (e.g., `haskellTestGenerator`)
- Ensure generated code compiles and behaves correctly
- Convenience script: `./bin/update-generation-tests.sh`

Both test types are code-generated but serve different purposes in ensuring Hydra's correctness.

### Test Categories

The common test suite currently includes:

#### 1. **Primitive Function Tests**

Tests for Hydra's standard library functions in [hydra.lib](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Libraries.hs):

**List primitives** ([Test/Lib/Lists.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Lib/Lists.hs)):
- `apply`, `at`, `bind`, `concat`, `cons`, `drop`, `elem`
- `group`, `head`, `init`, `intercalate`, `intersperse`, `last`
- `length`, `map`, `nub`, `null`, `pure`, `replicate`, `reverse`
- `safeHead`, `singleton`, `sort`, `tail`, `take`, `transpose`, `zip`

Example test cases:
- `lists.at`: Access elements at specific indices
- `lists.map`: Apply functions over lists
- `lists.concat`: Concatenate nested lists
- `lists.reverse`: Reverse list order

**String primitives** ([Test/Lib/Strings.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Lib/Strings.hs)):
- `cat`, `cat2`, `charAt`, `fromList`, `intercalate`
- `length`, `lines`, `null`, `splitOn`, `toList`
- `toLower`, `toUpper`, `unlines`

Example test cases:
- Unicode handling: `"ñ世🌍"` (combining characters, multi-byte)
- Empty string edge cases
- Control characters and special characters

#### 2. **Formatting Tests**

Case convention conversion tests ([Test/Formatting.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Formatting.hs)):
- `lower_snake_case` ↔ `UPPER_SNAKE_CASE` ↔ `camelCase` ↔ `PascalCase`
- Handles numbers and edge cases: `"a_hello_world_42_a42_42a_b"`

#### 3. **Type Inference Tests**

Tests for Hydra's type inference system ([Test/Inference](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Inference)):

- **[AlgebraicTypes.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Inference/AlgebraicTypes.hs)**: Sum types, product types, union/record inference
- **[NominalTypes.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Inference/NominalTypes.hs)**: Named type definitions
- **[Fundamentals.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Inference/Fundamentals.hs)**: Basic inference cases
- **[Simple.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Inference/Simple.hs)**: Simple type inference
- **[AlgorithmW.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Inference/AlgorithmW.hs)**: Algorithm W implementation tests
- **[KernelExamples.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Inference/KernelExamples.hs)**: Real kernel code examples
- **[Failures.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Inference/Failures.hs)**: Expected failure cases

### Test Case Types

The common test suite supports multiple test case types:

1. **Evaluation tests**: Verify that a term reduces to an expected result
2. **Case conversion tests**: Verify string case convention transformations
3. **Inference tests**: Verify that type inference produces the expected type
4. **Inference failure tests**: Verify that type inference fails as expected for invalid terms

### How It Works

#### 1. Test Definition (DSL)

Tests are defined in the Hydra DSL in `hydra-haskell/src/main/haskell/Hydra/Sources/Test/`:

```haskell
-- Example from Test/Lib/Lists.hs
listsReverse = TestGroup "reverse" Nothing [] [
    test "basic list" [1, 2, 3, 4, 5] [5, 4, 3, 2, 1],
    test "single element" [42] [42],
    test "empty list" [] []]
  where
    test name input output =
        primCase name _lists_reverse [intList input] (intList output)
```

#### 2. Code Generation

Test definitions are generated into each target language using Hydra's coders:

- **Haskell**: [src/gen-test/haskell/Hydra/Test/TestSuite.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/gen-test/haskell/Hydra/Test/TestSuite.hs)
- **Java**: [src/gen-test/java/hydra/test/testSuite/](https://github.com/CategoricalData/hydra/tree/main/hydra-java/src/gen-test/java/hydra/test/testSuite)
- **Python**: Generated to `hydra-python/src/gen-test/python/hydra/test/`

**Kernel test generation** using convenience scripts:
```bash
# Haskell kernel tests
./bin/update-kernel-tests.sh

# Or manually in GHCi
import Hydra.Generation
writeHaskell "src/gen-test/haskell" testModules Nothing
```

For Java and Python, use the hydra-ext package:
```haskell
import Hydra.Ext.Generation
writeJava "../hydra-java/src/gen-test/java" testModules Nothing
writePython "../hydra-python/src/gen-test/python" testModules Nothing
```

**Generation test creation** (language-specific):
```bash
# Haskell generation tests
./bin/update-generation-tests.sh
```

See [Test Generation Architecture](#test-generation-architecture) below for details on extending to other languages.

#### 3. Test Runners

Each language has a test runner that executes the generated test suite:

**Haskell** ([TestSuiteSpec.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/test/haskell/Hydra/TestSuiteSpec.hs)):
- Uses HSpec framework
- Runs: `stack test` in `hydra-haskell/`
- Interactive: `stack ghci hydra:lib hydra:hydra-test` then `Test.Hspec.hspec Hydra.TestSuiteSpec.spec`

**Java** ([TestSuiteRunner.java](https://github.com/CategoricalData/hydra/blob/main/hydra-java/src/test/java/hydra/TestSuiteRunner.java)):
- Uses JUnit 5 with parameterized tests
- Runs: `./gradlew test` from root directory
- Executes evaluation tests via term reduction

**Python** ([test_suite_runner.py](https://github.com/CategoricalData/hydra/blob/main/hydra-python/src/test/python/test_suite_runner.py)):
- Uses pytest framework
- Runs: `pytest src/test/python/test_suite_runner.py` in `hydra-python/`
- Dynamically generates pytest test functions from the test suite
- Evaluation tests currently skipped (term reduction integration in progress)

### Guaranteeing Parity

The common test suite ensures that all Hydra implementations behave identically:

1. **Same test definitions**: All implementations run exactly the same tests (generated from one source)
2. **Same primitive functions**: Each language implements the same set of primitives with identical behavior
3. **Same reduction semantics**: Term evaluation produces identical results across languages
4. **Continuous validation**: Tests run on every build to catch regressions

This is critical for heterogeneous environments like Apache TinkerPop where the same logic must execute identically across multiple languages.

## Test Generation Architecture

Hydra's test generation system uses a **dependency inversion pattern** to support multiple target languages. The framework is language-agnostic, with language-specific implementations plugging in via the `TestGenerator` abstraction.

### TestGenerator Abstraction

The `TestGenerator` type (defined in [Generation/Generate.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Staging/Testing/Generation/Generate.hs)) parameterizes over namespace types:

```haskell
data TestGenerator a = TestGenerator {
  -- Build namespaces for a module, resolving imports and primitives
  testGenNamespacesForModule :: Module -> Flow Graph (Namespaces a),

  -- Create a test codec from resolved namespaces
  testGenCreateCodec :: Namespaces a -> TestCodec,

  -- Generate a complete test file for a module and test group
  testGenGenerateTestFile :: Module -> TestGroup -> Flow Graph (FilePath, String)
}
```

### Language Implementations

Each language provides a `TestGenerator` implementation:

**Haskell** ([HaskellCodec.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Staging/Testing/Generation/HaskellCodec.hs)):
```haskell
haskellTestGenerator :: TestGenerator H.ModuleName
haskellTestGenerator = TestGenerator {
  testGenNamespacesForModule = namespacesForModule,
  testGenCreateCodec = haskellTestCodec,
  testGenGenerateTestFile = generateHaskellTestFile
}
```

**Python** and **Java**: Implementations follow the same pattern, providing their own namespace resolution, codec creation, and file generation.

### Extending to New Languages

To add generation test support for a new language:

1. **Create a codec module** (e.g., `PythonCodec.hs`):
   - Implement functions to encode Hydra terms/types to language-specific test code
   - Create language-specific namespace resolution

2. **Define a TestGenerator**:
   ```haskell
   pythonTestGenerator :: TestGenerator PythonModuleName
   pythonTestGenerator = TestGenerator {
     testGenNamespacesForModule = pythonNamespacesForModule,
     testGenCreateCodec = pythonTestCodec,
     testGenGenerateTestFile = generatePythonTestFile
   }
   ```

3. **Create an executable** in `src/exec/update-generation-tests-LANG/`:
   - Import your test generator
   - Call `generateGenerationTestSuite` with it
   - Add to `package.yaml` executables section

4. **Add convenience script** `bin/update-generation-tests-LANG.sh`

This architecture ensures the core framework remains language-agnostic while supporting arbitrary target languages.

## Language-Specific Tests

In addition to the common test suite, each implementation has language-specific tests:

### Haskell-Specific Tests

Located in [hydra-haskell/src/test/haskell](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/test/haskell):

- Haskell coder tests
- DSL tests
- Property-based tests (QuickCheck)
- Integration tests

Generation tests (in `src/gen-test/haskell/Generation/`) verify Haskell code generation.

### Java-Specific Tests

Located in [hydra-java/src/test/java](https://github.com/CategoricalData/hydra/tree/main/hydra-java/src/test/java):

- Java coder tests
- Serialization tests
- Integration tests
- Performance tests

### Python-Specific Tests

Located in [hydra-python/src/test/python](https://github.com/CategoricalData/hydra/tree/main/hydra-python/src/test/python):

- `test_python.py` - Python-specific functionality
- `test_json.py` - JSON encoding/decoding
- `test_grammar.py` - Grammar parsing
- `test_generated_code.py` - Generated code validation

Run with: `pytest` in the `hydra-python/` directory

## Adding New Tests

### To the Common Test Suite

1. **Create test definitions** in `hydra-haskell/src/main/haskell/Hydra/Sources/Test/`
   - Add to existing test groups or create new ones
   - Use the testing DSL (`TestGroup`, `primCase`, etc.)

2. **Register tests** in [TestSuite.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/TestSuite.hs)
   - Add test group binding
   - Include in appropriate parent group

3. **Regenerate kernel tests** in all implementations:
   ```bash
   # Haskell
   ./bin/update-kernel-tests.sh

   # Or manually in GHCi
   import Hydra.Sources.All
   import Hydra.Generation
   let allModules = mainModules ++ testModules
   writeHaskell "src/gen-test/haskell" allModules baseTestModules

   # Java and Python (from hydra-ext)
   import Hydra.Ext.Generation
   import Hydra.Sources.All
   let allModules = mainModules ++ testModules
   writeJava "../hydra-java/src/gen-test/java" allModules baseTestModules
   writePython "../hydra-python/src/gen-test/python" allModules baseTestModules
   ```

4. **Update generation tests** if needed:
   ```bash
   ./bin/update-generation-tests.sh
   ```

5. **Run tests** in each language to verify

**See also:**
- [DSL guide](DSL-guide.md) - Learn the testing DSL syntax (`TestGroup`, `primCase`, etc.)
- [Developer recipes](https://github.com/CategoricalData/hydra/blob/main/docs/src/recipes/index.md) - Step-by-step guides for common tasks

### Language-Specific Tests

Add tests directly to the language-specific test directory using that language's testing framework.

## Current Coverage

The common test suite currently provides:
- ✅ **List primitives**: ~30 functions with multiple test cases each
- ✅ **String primitives**: ~13 functions including Unicode handling
- ✅ **Case conversion**: All major case conventions
- ✅ **Type inference**: Basic inference, algebraic types, nominal types, failures
- 🚧 **Future expansion**: More primitive functions, coders, adapters, and kernel functionality

The test suite is continuously expanding to cover more of Hydra's functionality.

## See Also

- [Hydra-Haskell Testing](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell#test) - Haskell-specific test instructions
- [Hydra-Java Testing](https://github.com/CategoricalData/hydra/tree/main/hydra-java#testing) - Java test setup
- [Hydra-Python Testing](https://github.com/CategoricalData/hydra/tree/main/hydra-python#testing) - Python test environment
