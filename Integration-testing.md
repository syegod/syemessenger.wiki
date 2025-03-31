The project follows a **Test-Driven Development (TDD) approach**, where the **test environment is written first**, followed by the implementation of production code.  

### Testing Strategy  

- **Integration Testing:** Ensures that different parts of the system work together correctly.  
- **Mock Testing:** Simulates dependencies to isolate and test individual components.  

### Key Components  

- **`ClientSdk` Class** – A dedicated class encapsulating **connection logic**, making it easier to interact with backend services during **integration tests**.  
- **JUnit & Mockito** –  
  - **JUnit** is used for writing **integration tests**.  
  - **Mockito** is used to **mock dependencies** in unit tests, ensuring controlled test conditions.  
- **Docker & Testcontainers** –  
  - Before running tests, a **test environment** is automatically set up using **Docker** and **Testcontainers**.  
  - This environment includes **PostgreSQL** and **Kafka**, ensuring that tests run in an **isolated, production-like setting**.  

This approach guarantees **reliable testing**, **faster debugging**, and a **stable codebase** throughout development.  
