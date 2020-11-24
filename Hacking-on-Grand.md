Proposals for new backends and dialects are welcome!

Before submitting a PR, please make sure all tests pass.

---

## Running tests

You can run all tests with the simple command `pytest`.

You can omit specific backends from running by passing the environment variable corresponding to that backend ([PR #4](https://github.com/aplbrain/grand/pull/4)):

```shell
TEST_SQLBACKEND=0 pytest
```

The above command will test all backends besides `SQLBackend`.

By default, `TEST_NETWORKXBACKEND` and `TEST_SQLBACKEND` are set to `1` (they _will_ run), and `TEST_DYNAMODBBACKEND` is set to `0` (it will _not_ run). This is because running DynamoDB tests necessitates a DynamoDB endpoint, which you may not have or want to use.

To explicitly run DynamoDB tests, run the following:

```shell
TEST_DYNAMODBBACKEND=1 pytest
```
