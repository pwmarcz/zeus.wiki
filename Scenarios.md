
# Test scenarios

## Setup

Follow README.md to create institution and admin user.

## Login as admin

- Go to `/`
- Click "Election operators login here"
- Fill in admin login and admin password, click "Login"
- You should see 'You are logged in as election administrator — "ZEUS"'

## Set up an election

Login as admin.

### Create election

- Fill form:
    - Election type: Simple election
    - Election name: anything
    - Election description: anything
    - Voting starts at: today, sometime in the past
    - Voting ends at: tomorrow
- Click "Save"
- You should see election list
- You should see your election as the first one

### View election

- Click election name
- You should see the election page, with "Edit election", "Election admin
  actions", "Polls", "Trustees list"

### Add a poll

- Click "Polls", "Add a poll"
- Fill poll name, click "Save"
- You should see polls list with your poll

### Add questions

- Click "Actions", "Manage questions"
- Fill in Question 1:
    - Question
    - Answers (you can add/remove)
    - Min/max number of answers
- TODO can I add more questions?

### Add voters

- Click "Voters"
- Click "Voter list actions", "Import voters"
- TODO example text
- Upload a file containing the following:
```
1,foo@example.com,Foo,Foo,,,
2,bar@example.com,Bar,Bar,,,
3,baz@example.com,Baz,Baz,,,
```
- You should see a list of voters to be confirmed
- Click "Confirm voters"
- You should see a list of voters

### Notify voters

- Click "Voter list actions", "Notify voters"
- Customize the email
- Click Send
- Emails should be sent (if testing locally, check console)


