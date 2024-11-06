# Microsoft Teams Chat Bot Overview

Welcome to the Microsoft Teams Chat Bot documentation. This bot, powered by Azure Bot Service, enhances team collaboration by providing seamless access to various data sources directly within Microsoft Teams.

## Features

- **Microsoft Teams Integration:** Engage with the bot directly within your Teams environment for a cohesive user experience.
- **Azure Bot Service:** Leverage Azure's robust infrastructure for reliable and scalable bot operations.
- **Data Retrieval:**
  - **ConnectWise Integration:** Access and manage ConnectWise data effortlessly.
- **Extensibility:** Designed with scalability in mind, allowing for future integrations with additional data sources.

## Getting Started

To begin using the S3 Power Bot, follow the detailed installation and setup instructions below:

### Installation

1. **Open Microsoft Teams**:
   - Start by opening Microsoft Teams on your desktop or web browser.

2. **Access the Apps Panel**:
   - In the left side panel, click on **Apps** to open the application directory within Teams.

3. **Find S3 Power Bot**:
   - Within the Apps panel, locate **Built for your org** to find applications specific to your organization.
   - Search for **S3 Power Bot**. Look for the bot with the S3 logo.
   - **Important**: Be sure to select the bot with the S3 logo. Do not add the one without the logo, as it may not be the correct bot for your organization.

4. **Add the Bot to Teams**:
   - Click on **S3 Power Bot** with the S3 logo and follow the prompts to add it to your Teams environment.

5. **Initiate the Login Process**:
   - Once added, send a message to the bot to activate the login process.
   - The bot will respond with a unique code for authentication.

6. **Log In**:
   - Use the code provided by the bot to log in securely.
   - After successful login, the bot will greet you with a Welcome message, confirming that setup is complete.

### Commands

After installation and login, you can use the following commands with S3 Power Bot:

- **Retrieve a Ticket**: Use the command `/ticket {ticket number}` to retrieve details for a specific ConnectWise ticket.
  - Example: `/ticket 12345` will return information about ticket number 12345.

- **Submit a Bug Report**: You can also submit bug reports via the **Help** page in the bot.
  - Simply go to **Help** -> **Submit Bug Report** -> **Enter Information**.
- This will automatically send a bug report to the dev team.
