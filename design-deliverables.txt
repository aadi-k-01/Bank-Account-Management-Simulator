================================================================================
PROJECT P16: BANK ACCOUNT MANAGEMENT SIMULATOR
Technical Deliverables, Architecture & Design Specification
================================================================================

--------------------------------------------------------------------------------
1. FRONTEND TECHNOLOGY
--------------------------------------------------------------------------------
The frontend is developed with React and communicates with the Java backend
through a REST API using JSON.

- Frontend: React with JavaScript (built with Vite), requiring Node.js and npm.
  * Screens for Accounts, Deposit and Withdrawal, Transfers, Statements and
    Concurrency Testing.
  * Displays validation and error messages returned by the backend.
  * The Vite development server forwards API requests to the backend.

- Backend API: the JDK HTTP server (com.sun.net.httpserver).
  * Uses a thread pool so that requests are processed concurrently.
  * API handlers call BankFacade only; all business rules remain in Java.
  * Money values are exchanged as strings to preserve decimal precision.
  * Runs locally; a deployed system would require HTTPS and authenticated
    sessions.

--------------------------------------------------------------------------------
2. JAVA DESIGN & ARCHITECTURE (ALIGNED WITH architecture.png)
--------------------------------------------------------------------------------
High-Level Execution Flow:
  Application -> BankFacade -> TransferCoordinator
  Foundation: Concurrency (synchronized / ReentrantLock, ordered locking)
              Custom Exceptions | File Persistence

Package Structure (under src/):
  src/
  ├── com/bank/facade/        # BankFacade
  ├── com/bank/coordinator/   # TransferCoordinator, TransferTask (Runnable)
  ├── com/bank/validation/    # Validation chain (PIN -> limit -> balance),
  │                           # Savings/Current rule strategies
  ├── com/bank/model/         # Bank, Customer, Account (abstract),
  │                           # SavingsAccount, CurrentAccount, Transaction,
  │                           # AccountState (Active/Frozen/Closed)
  ├── com/bank/command/       # Command & Memento (atomic reversible actions)
  ├── com/bank/factory/       # AccountFactory, TransactionBuilder
  ├── com/bank/exception/     # InsufficientFundsException,
  │                           # InvalidAmountException, InvalidPinException,
  │                           # LimitExceededException, AccountStateException
  ├── com/bank/observer/      # Transaction logging / balance notifications
  ├── com/bank/decorator/     # Account limit wrappers
  ├── com/bank/adapter/       # Validation adapter
  ├── com/bank/report/        # Statement query interpreter, InterestVisitor
  ├── com/bank/proxy/         # Thread-safe account proxy
  ├── com/bank/persistence/   # FileStorage (save/load records across restarts)
  ├── com/bank/app/           # Main (starts the server)
  └── com/bank/api/           # HTTP handlers and JSON conversion

Architecture Layers & Key Responsibilities:
- Application -> BankFacade
  * Single simplified entry point connecting the UI layer to core banking
    services.
- Transaction Entry -> TransferCoordinator
  * Orchestrates concurrent transfers across multiple threads using fixed lock
    ordering (always locking the account with the smaller accountId first) to
    prevent deadlocks when threads transfer A -> B and B -> A simultaneously.
- Validation & Rules
  * Runs ordered checks (PIN -> daily withdrawal limit -> balance/overdraft
    rules) before mutating any account balance.
- Account Model
  * Represents Bank -> Customer -> Accounts hierarchy, account lifecycle states
    (Active / Frozen / Closed), and balance/event notifications.
- Accounts & Behaviour
  * Creates SavingsAccount (minimum balance, interest) and CurrentAccount
    (overdraft limit) via factory logic, enforcing subclass-specific rules
    inside the withdraw() template. Limit wrappers add extra limits to an
    account.
- Creation & Shared Data
  * Manages the shared Bank instance, Transaction construction, and shared
    interest rate / account type lookup tables.
- Atomic Reversible Action
  * Executes Deposit, Withdraw, and Transfer as commands with balance snapshots
    so that if an error or InsufficientFundsException occurs mid-transfer, both
    sides are rolled back completely (both update or neither does).
- Queries & Reports
  * Provides statement queries (Interpreter), interest reports (Visitor),
    and a thread-safe account proxy (Proxy).

Design Patterns (as shown in architecture.png):
- Entry & Coordination:
  * Facade                  : BankFacade simplifies UI-to-service interaction.
  * Coordinator             : TransferCoordinator manages concurrent transfers.
- Validation & Rules:
  * Chain of Responsibility : Sequential checks (PIN -> limit -> balance).
  * Strategy                : Swappable Savings vs. Current withdrawal rules.
  * Adapter                 : Fits a differently shaped rule check into the
                              validation chain's interface.
- Account Model:
  * Composite               : Bank -> Customer -> Accounts hierarchy.
  * State                   : Active / Frozen / Closed account lifecycle.
  * Observer                : Transaction logging / balance notifications.
- Accounts & Behaviour:
  * Factory                 : Creation of SavingsAccount / CurrentAccount.
  * Template Method         : Shared withdraw() flow with subclass rules.
  * Decorator               : Limit wrappers around accounts.
- Creation & Shared Data:
  * Singleton               : One shared Bank instance.
  * Prototype               : New objects copied from preconfigured templates.
  * Builder                 : Step-by-step Transaction construction.
  * Flyweight               : Shared interest rate / account type tables.
- Atomic Reversible Action:
  * Command + Memento       : Deposit/withdraw/transfer with rollback.
- Queries & Reports:
  * Interpreter             : Evaluates statement queries.
  * Visitor                 : Calculates interest across account types.
  * Proxy                   : Thread-safe access to an account.

Collections & Numeric Precision:
- Map<String, Account> (such as ConcurrentHashMap) for fast account lookup.
- Map<String, Customer> for customer records.
- List<Transaction> (ArrayList) inside each Account for statement history.
- Use BigDecimal (instead of double) for money to avoid floating-point drift
  during repeated concurrent transfers.

--------------------------------------------------------------------------------
3. SOLID PRINCIPLES
--------------------------------------------------------------------------------
- S — Single Responsibility Principle (SRP)
  Each class has one clear job: model classes hold domain data and rules,
  BankFacade/TransferCoordinator handle orchestration and locking, FileStorage
  handles disk I/O, and Main handles user interaction.

- O — Open/Closed Principle (OCP)
  New account types (such as FixedDepositAccount) or new validation checks can be
  added by extending Account or adding a new handler/strategy without modifying
  existing transfer coordination logic. (AccountFactory and FileStorage may
  still need a small change to create and load a new account type.)

- L — Liskov Substitution Principle (LSP)
  Both SavingsAccount and CurrentAccount can be used anywhere an Account or
  Transactable reference is expected, allowing transfers and statements to work
  polymorphically.

- I — Interface Segregation Principle (ISP)
  Interfaces remain small and focused (such as Transactable exposes only deposit
  and withdraw) instead of forcing classes to implement unrelated reporting,
  persistence, or UI methods.

- D — Dependency Inversion Principle (DIP)
  High-level services (BankFacade, TransferCoordinator) depend on abstractions
  (Account, Transactable, rule/command interfaces) rather than concrete
  account subclasses.

--------------------------------------------------------------------------------
4. DATABASE USED
--------------------------------------------------------------------------------
- Relational / External Database: None.
- Reason: The Java backend uses the standard library only, with no external JDBC
  drivers, SQL servers, or third-party libraries.
- Persistence Strategy Used Instead: File-based Storage (FileStorage)
  * Uses standard Java I/O (java.nio.file.* / java.io.*) to save and load data
    so records survive restarts.
  * Text file format under data/:
    - data/customers.txt
    - data/accounts.txt
      SAVINGS|<accountId>|<customerId>|<balance>|<minBalance>|<interestRate>|<state>|<pinSalt>|<pinHash>
      CURRENT|<accountId>|<customerId>|<balance>|<overdraftLimit>|<state>|<pinSalt>|<pinHash>
      (state = ACTIVE, FROZEN or CLOSED; the PIN is not stored as plain text)
    - data/transactions.txt
  * If the data/ folder or its files are absent, FileStorage creates them
    at startup.

--------------------------------------------------------------------------------
5. CONCURRENCY RULES
--------------------------------------------------------------------------------
General rule: each Account has one ReentrantLock. State check, limit check,
balance check, update and transaction record all happen while it is held, and
it is released in a finally block. ConcurrentHashMap protects the account map
only, not the balance inside an Account.

C1. Deposit and withdraw on the same account at the same time
    They run one after the other; which goes first is not guaranteed.
    Example: balance 1000, deposit 500, withdraw 1200 (no overdraft/minimum):
    - Deposit first  : both succeed, final balance 300.
    - Withdraw first : withdrawal rejected, deposit succeeds, final 1500.
    Both results are valid. No update is ever lost.
C2. Two withdrawals at once
    The second one checks the balance and daily limit again after the first.
C3. Transfers A -> B and B -> A at once
    Both lock the smaller accountId first, so they cannot deadlock.
C4. Transfer while either account is being used
    It holds both locks, so no one sees money debited but not yet credited
    through an account lock.
C5. Freeze/close during a transaction
    State changes use the same lock. The change happens before the transaction
    (which is then rejected) or after it completes.
C6. Statement or interest run during updates
    A statement returns a copy of balance and history taken under the lock.
    Interest is calculated and credited under the lock. The proxy uses this
    same lock.
C7. Save during transactions
    Money operations take the read lock of a bank-wide ReadWriteLock; saving
    takes the write lock, so it never captures half a transfer.
    Lock order is always: bank lock, then account locks.
C8. Observers
    Notified after locks are released. A failing observer does not undo a
    completed transaction. Notification order may differ from transaction order.
C9. Shared instance and IDs
    Singleton uses an enum or static holder. IDs come from AtomicLong and
    continue from the highest saved ID after a restart.

--------------------------------------------------------------------------------
6. FAILURE AND EDGE CASES
--------------------------------------------------------------------------------
Input:
- Zero, negative, non-numeric or more than 2 decimal places: reject.
- Unknown account, or transfer to the same account: reject.
- Compare BigDecimal values with compareTo, not equals.

Account rules:
- Frozen: no deposit, withdrawal or transfer; statements are allowed.
- Closed: no money operations and cannot be reopened.
- Closing needs a zero balance.
- Savings cannot go below minimum balance; Current cannot exceed overdraft.
- Daily limit counts that day's withdrawals and outgoing transfers, and is
  rebuilt from saved transactions after a restart.
- Three wrong PINs in a row freeze the account. A correct PIN resets the count.

Failure:
- Transfer fails midway: restore both balances and limit usage while both locks
  are still held, and record no successful transaction.
- Crash while saving: write a temporary file, then rename it over the old one.
  Limitation: this protects each file, not all three files together.
- Missing file: create it. Corrupted line: stop loading and report the file and
  line number; do not overwrite the existing data.

--------------------------------------------------------------------------------
7. TESTS TO DEMONSTRATE
--------------------------------------------------------------------------------
- 100 threads deposit 10 each: balance rises by exactly 1000.
- Many A -> B and B -> A transfers: all finish, and A + B is unchanged.
- Two withdrawals that together exceed the funds: only one succeeds.
- Forced failure during transfer: both balances are unchanged.
- Restart: balances, states, PINs and daily limits are preserved.
