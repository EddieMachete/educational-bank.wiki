The member account holds the personal information of a bank member:

- First name
- Last name
- Member ID

It is associated to a Bank's branch.

Bank accounts are created under this business entity.

## Create member account

**Given** that a _bank associate_ is logged in
**and** the _bank associate_ is at the _create member account_ screen
**when** the _bank associate_ enters a _first name_ and a _last name_
**and** the _bank associate_ presses the _create account_ button
**then** the system sends the request to the API
**and** validates the parameters
**and** creates the member account, including a member ID
**and** returns the member information and new member ID
