# HealthTrack-QA-Testing.

HealthTrack: Patient Portal (Manual Testing Case Study)
This repository is a deep dive into the Quality Control phase of a healthcare web application. Since health data is sensitive, I focused on ensuring data integrity and finding edge cases where the system might fail a doctor or patient.

Project Objective
To manually validate a diagnostic report system where patients view their lab results. My goal was to ensure that what is in the MySQL database is exactly what the user sees on the React frontend.

What’s Inside?
I have documented 50+ manual test cases covering the following areas:

Functional Validation: Checking if report downloads, search filters, and date ranges work as intended.

Data Integrity: Ensuring that a "Pulse Rate" of 0 or a "Negative" age doesn't get saved to the database.

Security & Access: Verifying that a patient cannot see another patient's medical records by changing the URL ID.

Edge Cases: Testing system behavior during slow 2G internet speeds and empty state handling.

Testing Artifacts
SDLC/STLC Approach: Followed a structured cycle from requirement analysis to bug closure.

Severity vs. Priority: All bugs were logged based on their impact on patient safety (High Severity) versus UI fixes (Low Severity).

Bug Lifecycle: Used a clear flow (New -> Fixed -> Retest -> Closed) to track issues.

Manual Testing Scenarios
Here is how I tested the HealthTrack system to make sure it was reliable:

1. The "Future Date" Test:

What I did: Tried to set a birth date in the year 2050.

Result: The system blocked it with an error message.

2. The "Slow Internet" Test:

What I did: Tried to download a lab report while on very slow internet.

Result: A loading spinner appeared so the user knew it wasn't frozen.

3. The "Secret URL" Test:

What I did: Copied a report link and tried to open it without logging in.

Result: The app immediately sent me back to the Login page for safety.

4. The "Symbol" Test:

What I did: Typed random symbols like !@#$% into the Search bar.

Result: The system stayed stable and didn't crash.

5. The "Mobile Screen" Test:

What I did: Opened the dashboard on a very small phone screen.

Result: The tables were easy to scroll so no data was cut off.

