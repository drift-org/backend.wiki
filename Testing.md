This document describes how to write unit tests for our backend. For full context on the decisions made for testing, see the [Backend Unit Testing document](https://docs.google.com/document/d/1535RsNuq7JvrrWPEMEcnSK2xvB_fewSktUN3siO7ulw/edit#).

# Writing Tests

## Technologies
- [Ginkgo](https://onsi.github.io/ginkgo/) framework
- [Gomega](https://github.com/onsi/gomega) assertions
- [MongoDB Community Edition](https://docs.mongodb.com/manual/administration/install-community/)

## Prerequisites

1. Install [MongoDB Community Edition](https://docs.mongodb.com/manual/administration/install-community/) locally if you haven't already.
2. Start mongodb locally (in a separate tab) using the [mongo shell](https://docs.mongodb.com/manual/mongo/#local-mongodb-instance-on-default-port), and get the outputted connection URL.
   ```sh
   mongo --host localhost # IMPORTANT: make sure you have it on localhost, and not something like 127.0.0.1
   ``` 

3. Add the `TESTING_MONGO_URL` to the `.env` file. This is the outputted url. 
   For example, it should look something like:
   ```
   TESTING_MONGO_URL=mongodb://localhost:27017/?compressors=disabled&gssapiServiceName=mongodb
   ```
4. Run `make install`
5. Run tests with `make test`

## Testing Philsophy

### What are we testing?
We are testing our controllers and middleware. Full routing tests will be saved for integration/end-to-end testing.

### What is a unit test?
- Isolated and does not rely on external dependencies
- Can run concurrently with other tests
- Consistent and deterministic in its results
- Easy to debug on failure