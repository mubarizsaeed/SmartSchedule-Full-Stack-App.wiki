
# SmartSchedule - All-in-One Calendar App
<img src="https://github.com/GrantHouch/Group123/blob/main/images/Calender_Logo_Refined.png" alt="Calendar Logo" width="200"/>

Welcome to the SmartSchedule GitHub Wiki! SmartSchedule is a comprehensive all in one schedule application designed to streamline your scheduling needs. Below, you'll find information on installation, features, usage instructions, and how to contribute to the project.


# Full Stack diagram: 
![](https://github.com/GrantHouch/Group123/blob/main/images/Untitled-2023-12-19-2308.png)




# Frontend Documentation :
- Main app based on Thunkable from the user end 
![](https://github.com/GrantHouch/Group123/blob/main/images/Frontend.png)


- Our app link on Thunkable is here : https://x.thunkable.com/projects/6571e332785ed6734eda7a88/03f1d70c-dddc-4815-852b-69bf03bdc300/designer
### Screenshots of frontend First time setup block code : 
<img src="https://github.com/GrantHouch/Group123/blob/main/images/First%20Time%20Setup.png" alt="First Time Setup Image" width="300"/>
<img src="https://github.com/GrantHouch/Group123/blob/main/images/innerFirstTimeSetup.png" alt="Inner First Time Setup Image" width="300"/>



![](https://github.com/GrantHouch/Group123/blob/main/images/Thunkable%20Blocks.png)


1. **First Time Setup:**
    - User clicks the "First Time Setup" button.
    - Thunkable redirects to the web viewer.

2. **Web Viewer Setup:**
    - Displays sign-up page with Brightspace form.

3. **Backend Connection:**
    - Web viewer's code connects to Brightspace via Python Flask webscraper.

4. **User Inputs Credentials:**
    - Enters Brightspace username and password.

5. **Python Script Communication:**
    - Webviewer extracts data from brightspace and sends message to thunkable 
    - Thunkable webviewer receives message from Flask website then filters and processes messages and extracts relevant data.

6. **Filtering Output:**
    - Extracts calendar token, email, and password.
    - Removes unnecessary characters.

7. **Storage of Credentials:**
    - Thunkable securely stores extracted information within Firebase RTDB.

### Screenshots of frontend Sign in block code : 
<img src="https://github.com/GrantHouch/Group123/blob/main/images/SigninFront.png" alt="Signin Front Image" width="300"/>
<img src="https://github.com/GrantHouch/Group123/blob/main/images/InnerSignin.png" alt="Inner Signin Image" width="300"/>


![](https://github.com/GrantHouch/Group123/blob/main/images/Thunkable%20Blok%20Two%20.png)

1. **Retrieve Stored Credentials:**
    - Upon accessing the sign-in screen, Thunkable fetches stored Brightspace credentials from Firebase.
    - The credentials are stored securely, associating each user with their email, password, and calendar token.

2. **User Input Handling:**
    - User enters their Brightspace email and password in the sign-in form.
    - Thunkable uses cloud variables (`email` and `password`) to capture and store the entered details.

3. **Verification and Calendar Token Check:**
    - Thunkable checks if the entered user details are verified.
    - Additionally, it verifies if a calendar token is associated with the user's credentials.

4. **Navigation to Calendar Screen:**
    - If both verification and calendar token conditions are true, Thunkable navigates the user to the first screen, which is the calendar screen.
    - Otherwise, an error message may be displayed, prompting the user to check their credentials.

### Calender Screen:
<img src="https://github.com/GrantHouch/Group123/blob/main/images/Phone%201%20screen%202.png" alt="Phone Screen 2 Image" width="300"/>

<img src="https://github.com/GrantHouch/Group123/blob/main/images/Tabet%201%20Screen%203.png" alt="Tablet Screen 3 Image" width="600"/>

![](https://github.com/GrantHouch/Group123/blob/main/images/CalendarBlock.png)
1. **Thunkable Web Viewer Connection:**
    - The block code is integrated into a Thunkable app with a web viewer component.
    - The web viewer connects to a specific website that converts a ics token to a user friendly Calendar UI.

2. **ICS File Conversion:**
    - The Thunkable app fetches the ICS file from the connected website.
    - The block code includes logic to parse and convert the raw ICS file data into a more user-friendly format.

3. **User-Friendly UI Display:**
    - The converted data is presented in a user interface (UI) within the Thunkable app.
    - The UI showcases assignment deadlines, exam deadlines, and TA office hour meetings in a clear and organized manner.

### Services Screen:
![](https://github.com/GrantHouch/Group123/blob/main/images/Services.png)
![](https://github.com/GrantHouch/Group123/blob/main/images/Services%20Screen.png)


1. **Campus Map Viewer:**
   - The first web viewer is designed to showcase the campus map.
   - It loads a URI associated with the campus map, allowing users to navigate and explore different locations on the campus.

2. **Shuttle Tracker Viewer:**
   - The second web viewer is dedicated to the shuttle tracker.
   - It loads a URI that provides real-time information on the location and status of campus shuttles.

3. **Academic Calendar Viewer:**
   - The third web viewer focuses on the academic calendar.
   - It loads a URI containing details about important academic dates, such as semester start and end dates, holidays, and exam periods.

4. **Dining Hall Schedules Viewer:**
   - The fourth web viewer is tailored for dining hall schedules.
   - It loads a URI that displays information about dining hall operating hours, menu updates, and special events.




# Backend Documentation : 

### Webscraper and cloud function Overview : 
This documentation provides an overview of the webscraper and cloud function used to retrieve a user's calendar token after they provide their Brightspace credentials. The backend is implemented using Flask and includes a Playwright script in Python.

### Screenshots of cloud function: 
![](https://github.com/GrantHouch/Group123/blob/main/images/BackendDocument1.png)
- Basic Flask app setup for a web application.
- Imports necessary modules, including Flask and Playwright for asynchronous operations.
- Initializes a Flask app and a global variable, `duo_code`.
- Defines a route (`/`) that renders the 'index.html' template when accessed which will be used as a webviewer in thunkable.

![](https://github.com/GrantHouch/Group123/blob/main/images/BackendDocument2.png)
- **Endpoint:** `/run_script`
- **Method:** POST
- **Description:** Handles a POST request with JSON data.
- Retrieves username, password, and authentication method from the request JSON.
- Checks if the authentication method is 'duoCodeMobile' or 'duoPush'.
- Calls the asynchronous function `run_playwright_script` if the authentication method is supported.
- If an unsupported authentication method is provided, returns a message indicating that.
- Returns a JSON response with the output of the Playwright script or an error message.

![](https://github.com/GrantHouch/Group123/blob/main/images/BackendDocument3.png)
- **Endpoint:** `/send_duo_code`
- **Method:** POST
- **Description:** Handles a POST request with JSON data.
- Retrieves Duo code from the request JSON and assigns it to the global variable `duo_code`.
- Prints the received Duo code to the console.
- Returns the Duo code as a string in the response.

![](https://github.com/GrantHouch/Group123/blob/main/images/Backend%20Document%204.png)
- **Function Name:** `run_playwright_script(username, password, auth_method)`
- **Parameters:**
  - `username`: Brightspace username
  - `password`: Brightspace password
  - `auth_method`: Authentication method ('duoCodeMobile' or 'duoPush')

- **Functionality:**
  - Initializes variables `link_text` and `auth`.
  - Sets up Playwright, launches a headless Chromium browser, and creates a new page.
  - Navigates to 'https://brightspace.uri.edu'.
  - Automates Brightspace login using the provided username and password.
  - For 'duoCodeMobile', clicks the 'Send a passcode' button and completes Duo authentication.
  - For 'duoPush', directly clicks the 'Yes' button for Duo authentication.
  - Waits until the page URL matches 'https://brightspace.uri.edu/d2l/home'.
  - Captures authentication information using Playwright's context storage state.
  - Navigates to the 'Calendar' link in the navigation and subscribes to the calendar.
  - Waits for the calendar iframe to load and extracts link text from a specific element.

- **Return:**
  - Returns a tuple containing `link_text`, `username`, `password`, and `auth`.


### Database Schema : 
![](https://github.com/GrantHouch/Group123/blob/main/images/Database%20Schema.png)



