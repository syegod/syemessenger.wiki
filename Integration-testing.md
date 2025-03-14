When working on the project, a TDD approach was used, in which the test environment is written first, and then the production code.

To connect to the server and test the backend application, ClientSdk class was written, which encapsulates the connection logic and allows conveniently work with backend services in integration tests. 

JUnit and Mockito are responsible for integration and mock testing respectively.

Using Docker and testcontainers, a test environment with Postgres and Kafka is set up before all tests are started.
