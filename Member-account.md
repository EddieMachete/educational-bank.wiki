The member account holds the personal information of a bank member:

- First name
- Last name
- Member ID

It is associated to a Bank's branch.

Bank accounts are created under this business entity.

## Create member account

1. **Given** that a _bank associate_ is logged in
2. **and** the _bank associate_ is at the _create member account_ screen
3. **when** the _bank associate_ enters a _first name_ and a _last name_
4. **and** the _bank associate_ presses the _create account_ button
5. **then** the system sends the request to the API
6. **and** validates the parameters
7. **and** creates the member account, including a member ID
8. **and** returns the member information and new member ID
