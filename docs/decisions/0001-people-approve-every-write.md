# 0001: People approve every write

**Status:** accepted for release 1

**Context:** A wrong answer can be corrected. A wrong change to a customer record can spread before anyone notices.

**Decision:** The agent may only propose changes. A person approves each one in Salesforce before it is written.

**Trade-off:** Updates are slower and need someone available. In return, every change has a named approver and a record of the evidence behind it.
