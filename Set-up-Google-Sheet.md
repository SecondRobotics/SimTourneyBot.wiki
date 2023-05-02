After creating a Google Cloud Platform (GCP) service account and downloading a private key as a JSON file, you will want to look for two specific strings within the file. You are looking for the private key and the client email.

* Make sure the proper private key and client email are saved in your `.env` file.
* Share (with editing access) the desired Google Sheet with the client email.
* Copy the sheet id from the Google Sheets URL. For example, if the URL is `https://docs.google.com/spreadsheets/d/1YN8b-bpMoQTo_GTl2xIxl0VwrHN_BnM0j4s0nMCxcvA/edit`, then the sheet id is `1YN8b-bpMoQTo_GTl2xIxl0VwrHN_BnM0j4s0nMCxcvA`. Make sure the proper sheet id is saved in your `.env` file.

You must open your Google Sheet and fill in the "Schedule" worksheet with the necessary match schedule for your event!

Also, make sure that your "Schedule" and "Matches" worksheets are formatted correctly (the header row should be unmodified). To regenerate these worksheets, you may delete them from your Google Sheet and relaunch the executable.