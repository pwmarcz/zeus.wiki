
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

### Freeze the election

- Go to "Election admin actions"
- Click "Freeze election"
- You should see a confirmation modal
- Click "Confirm freeze"
- You should see "Election status" change to "Voting"
- Notify voters again. This time, they should receive a link  for voting.

## Vote in election

### Enter the election site

- Log out
- Go to link received in email ("follow the link below")
- You should see election information

### Vote!

- Click "Enter voting booth"
- You should see an intro page with "Start button"
- Click "Start"
- You should see choices
- Select some choices
- Click "BALLOT_CONTINUE_BUTTON"
- You should proceed to the second page
- Select "ELECTION_TERMS_LABEL" checkbox
- Click "SUBMIT_BALLOT"
- You should see "Your vote has been successfully cast."
- You should receive an email with encrypted vote
- TODO a lot of untranslated text

## Finish the election

### Manually set voting to end now

TODO isnt't there a management command for that?

Enter Django shell using `python manage.py shell`. Type `%cpaste`, then paste the following (including `--`) and press Enter:
```
from helios.models import Election
from datetime import datetime

e = Election.objects.latest('created_at')
e.voting_ends_at = datetime.now()
e.save()
exit()
--
```

### Close election

- Log in as admin again
- Go to election list, click election name
- Click "Close election"
- You should see a modal. TODO message
- Click "Confirm election close"
- You should see "Election closed at... Waiting for results."
- Then, you should immediately see "Election status: Completed"
- You can view the results in a PDF

## Trustees

- Create a new election (see "Create a new election"), but in "Trustees" enter:
```
John Doe,johndoe@example.com
```
- Go to "Trustees list". You should see a single trustee
- Click "Send trustee login url". An email should appear in your console.
- Open an incognito window, and enter the trustee login link from email
- Download your trustee key, and save it.
- Enter the link again, upload the file again, click Verify to confirm you possess the key
- Go back to main window with trustees list. You should see "Key verified".

### After the election

TODO...