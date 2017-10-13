Welcome to the gtrr wiki!

### Test batch steps
A test batch can be a directory of scripts or an object. Test scenarios in one batch might be executed in parallel where this is supported. If supported this should be an opt-in feature.

#### Before all
#### Before each
#### Test scenario
#### After each
#### After all

### Test batch operations

#### Describe (batch)
Give a description of the test batch

#### Detail (test case)
Give a specification for a test scenario


### Batch dependency /  embedding
Dependency or embedding of test batches is left to be explicitely implemented by the tester, most probably during `before_all` o `after_all`  phases.