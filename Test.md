

LiteJS provides a dead simple testing framework with
[structure](#structure),
[assertions](#assertions),
[mocks](#mocks),
and [snapshots](#snapshots).


# Get Started

 1. Install LiteJS command line tools to get command line utility `lj`.
    ```javascript
    npm install -g @litejs/cli
    ```

 2. Write your first unit test.
 3. Run tests.
    ```javascript
    lj test
    ```

# Options

`lj test` accepts several options.

 - **--globals=describe** - Expose methods in global scope.
   > `--no-globals` `--globals=describe,it,test,should`
 - **--seed=1234** - Mock randem with specified seed.
 - **--stack=4** - Show 4 lines is stacktrace.
 - **--timeout=999** - Timeout for test cases.

# Structure

```javascript
describe("My first TestSuite")
.test("it should pass a TestCase", function(assert) {
    assert.plan(2)                // Declare the number of planned assertions
    assert.notOk(false)
    assert.notEqual(1, "1")
})
.it("should pass more tests", function(assert) {
    assert.setTimeout(5000)       // Set testcase timeout to 5sek (default 1sek)

    assert                        // Assertions can be chained
    .equal(1, 1)
    .throws(function() {
        throw Error("Test")
    })

    assert.end()                  // Without a plan you have to call `end` explicitly
})
.it("can have a planned test without a function")
.it("# can have a commented out test", function() {
    // does not run
})
```

## Assertions

 - **assert.equal(actual, expected[, message])** - deep strict equality between the actual and expected parameters
 - **assert.notEqual(actual, expected[, message])** - not deeply and strictly equal
 - **assert.notOk(value[, message])** - check that value is `falsy`
 - **assert.notStrictEqual(actual, expected[, message])** - `actual !== expected`
 - **assert.ok(value[, message])** - check that value is `truthy`
 - **assert.strictEqual(actual, expected[, message])** - `actual === expected`
 - **assert.throws(fn[, message])** - check that a function throws
 - **assert.type(value, expected[, message])** - check typeof value  
   Types: arguments, array, boolean, date, function, nan, null, number, object, regexp, string, undefined

### Assert controll

 - **assert.end()** - End testCase
 - **assert.plan(count)** - Specify the number of assertions
 - **assert.setTimeout(ms)** - Override default 1sek timeout for testCase
 - **assert.wait()** - Returns a callback for resuming assertions

## Mocks

 - **mock.fn([behaviorFn|resultsArray|resultsMap|value])** - create a function to record invocations
 - **mock.rand([seed])** - freeze time, time=now when omitted.  
 - **mock.spy(object, name, newFn)** - replace a method on an object
 - **mock.swap(object, name, newFn)** - replace a method on an object
 - **mock.tick([ms])** - tick time ahead `ms` milliseconds or till next timer when omitted
 - **mock.time([time])** - freeze time, time=now when omitted.  
   `time` can be string for `Date.parse()` or milliseconds since the Epoch.

Mocking time will overwrite global setTimeout and friends
to allow easier synchronous testing.

All mocks are restored on end of testCase.


## Snapshots

See [example implementation](/litejs/litejs/blob/master/test/_snapshot.js)


## Example

```javascript
test ("mocks, spies, and stubs", function(assert, mock) {
    var fake = mock.fn()                // create a fake without behavior
    , spy = mock.fn(function() {})      // wrap existing function for behavior
    , results = mock.fn([1, 3, 4])      // return one member on each call in loop
    , mapped = mock.fn({
        '1': 'got number one',          // map call arguments to value
        '"1"': 'got string one',
        '1,"1"': 'got two arguments',
        '': 'called without arguments',
        '*': 'any other call'
    })

    mock.time("2018-01-02T13:45:51.001Z")
    setTimeout(fake, 100)
    setImmediate(fake)

    assert.equal(fake.called, 0)
    mock.tick(1)                   // tick 1 ms, setImmediate will be fired
    assert.equal(fake.called, 1)
    mock.tick()                    // tick till next timer
    assert.equal(fake.called, 2)   // setTimeout has been fired
    assert.end()
})
```


