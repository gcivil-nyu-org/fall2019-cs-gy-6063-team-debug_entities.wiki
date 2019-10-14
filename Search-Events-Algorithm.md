Front End:

The events form template will have checkbox drop-down menus that specify parameters to filter out events. The following list details the search criterions for filtering out the event.

1. Borough - drop-down with checkboxes - select multiple boroughs to list the events
2. Date Range - datetime fields - allow users to specify a range of dates to list the events
3. Genre - drop-down with checkboxes - select multiple genres for events
4. Price Range - text boxes - specify a min-max price range for events
5. Custom Field - text field - this field allows to specify any raw text to lookup the entire the database.

Here is a good example of [Drop Down with Checkboxes](https://stackoverflow.com/questions/15393134/django-how-can-i-create-a-multiple-select-form) and [Select with Options](https://www.w3schools.com/tags/tryit.asp?filename=tryhtml_select)


Back End:

The POST request for the events form submit button will give out all the search criterions for the event provided by user.

We will use raw SQL queries and Python to filter the events from concert table based on the search criterions provided by the user. The resulting rows of events will be ordered by eventID for now.

Here is a good description of the idea - [SQL Raw Queries](https://docs.djangoproject.com/en/2.2/topics/db/sql/)