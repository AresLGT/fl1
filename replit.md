# Telegram Taxi Bot

## Overview
This is a Telegram bot-based taxi/service ordering application built with Node.js, Express, and the Telegram Bot API. The application provides a complete ecosystem for managing taxi and delivery services with real-time order matching between clients and drivers.

## Project Structure
- `server.js` - Main Express server with Telegram bot integration
- `client.html` - Client interface for ordering services
- `driver.html` - Driver interface for accepting orders
- `db.json` - JSON-based user database
- `alert.mp3` - Sound notification for new orders (drivers)
- `success.mp3` - Sound notification for successful order (clients)

## Features
- **Multiple Service Types**: Taxi, Cargo/Freight, Courier, Tow Truck
- **Role-based System**: Admin, Approved Drivers, Pending Drivers, Clients
- **Real-time Order Management**: Live order feed for drivers
- **In-app Chat**: Direct messaging between clients and drivers
- **Driver Approval System**: Admin can approve/reject driver applications
- **Telegram Web App**: Embedded web interfaces within Telegram

## Technology Stack
- Node.js with Express
- Telegram Bot API (node-telegram-bot-api)
- Vanilla JavaScript (client-side)
- JSON file-based database
- CORS enabled for cross-origin requests

## Configuration
The application uses environment variables for configuration:
- `TELEGRAM_BOT_TOKEN` - **Required** Your Telegram bot token from BotFather (bot features disabled without this)
- `ADMIN_ID` - Telegram user ID of the admin (defaults to 7677921905)
- `REPLIT_DEV_DOMAIN` - Automatically set by Replit for the web app URL

## Database Structure
The `db.json` file stores:
- `users` - User profiles with roles and custom names
- `driverCodes` - One-time driver registration codes with usage tracking

**Note**: The application will start successfully without a bot token, but Telegram bot features will be disabled. The web interfaces (client and driver portals) will still work for testing purposes.

## Setup Instructions
1. Get a Telegram bot token from [@BotFather](https://t.me/botfather)
2. Add your bot token to Replit Secrets as `TELEGRAM_BOT_TOKEN`
3. (Optional) Add your Telegram user ID as `ADMIN_ID` in Replit Secrets
4. The application will automatically run on port 5000
5. Start chatting with your bot in Telegram using `/start`

## Bot Commands
- `/start` - Initialize the bot and show available options (personalized by role)
- `/app` - Open the web app interface
- `/generate [N]` - (Admin only) Generate N unique one-time driver codes (1-10, default 1)
- `/codes` - (Admin only) Show all unused driver codes
- `/drivers` - (Admin only) List all approved drivers
- `/setname ID NAME` - (Admin only) Set custom name for a driver
- **One-time Code** - Send your unique 8-character code to apply as a driver

## User Roles
- **Client**: Default role, can order services
- **Driver (Pending)**: Applied to be a driver, awaiting approval
- **Driver (Approved)**: Can accept and fulfill orders
- **Admin**: Full access, can approve drivers and manage users

## Recent Changes

### November 21, 2025 - One-Time Driver Codes System
- **🎫 Unique One-Time Codes** - Complete driver registration system overhaul
  - Admin generates unique 8-character codes with `/generate` command
  - Each code can only be used once by one driver
  - Codes are tracked in database with creation/usage metadata
  - `/codes` command shows all unused codes
  - Prevents code reuse and unauthorized registrations
  - Codes stored with: creation date, creator ID, usage status, and user who redeemed it

### November 21, 2025 - UX & Security Improvements
- **🔐 Secure Driver Registration** - Improved from shared secret to unique codes
  - Replaced public `/register_driver` command
  - Each driver gets their own unique registration code
- **✨ Enhanced Welcome Messages** - Role-specific personalized greetings:
  - New clients: Warm welcome with service overview
  - Approved drivers: Motivational message with call to action
  - Admin: Full command list and dual interface access
  - Pending drivers: Status update with patience message
- **🎯 Button-Only Interface** - Clients use only buttons, no manual command typing required
- **🧹 Auto Chat Cleanup** - Messages between client and driver are automatically deleted after order completion
- **🧪 Unique Test IDs** - Each browser tester gets unique localStorage-based ID (prevents test conflicts)
- **📱 Improved Keyboards** - Better button layouts and descriptions for all user roles

### November 21, 2025 - Replit Environment Setup
- Successfully imported and configured project for Replit environment
- Installed all npm dependencies (express, cors, node-telegram-bot-api)
- Configured workflow to run on port 5000 with webview output
- Added TELEGRAM_BOT_TOKEN to Replit Secrets
- Created .gitignore to protect sensitive files
- Configured deployment as VM (for persistent bot polling and stateful operation)
- Verified both client and driver web interfaces are working correctly

### November 19, 2025
- **Fixed "Finish Order" button** - Added `/finish-order` endpoint to properly complete and remove orders
- **Persistent state restoration** - Both client and driver now restore active orders on app reopen via `/current-order/:userId` endpoint
- **Modern iPhone-style UI redesign**:
  - Client interface: Purple gradient background, glassmorphism cards, smooth animations
  - Driver interface: Pink gradient background, iOS-inspired design elements
  - Both use SF Pro font family, rounded corners, soft shadows, and smooth transitions
- **Enhanced order lifecycle** - Full support for pending → accepted → completed states with proper UI updates
- **Fixed button freeze issue**:
  - Replaced `location.reload()` with dynamic UI updates to prevent app freezing in Telegram WebApp
  - Added proper error handling and loading states for "Accept" and "Finish" buttons
  - Implemented polling interval management to prevent memory leaks
  - Added HTTP response validation before updating UI state

### November 18, 2025
- Configured for Replit environment
- Updated to use environment variables for configuration
- Set port to 5000 for Replit frontend
- Added cache control headers for proper iframe preview
- Converted to Unix line endings
- Removed duplicate bot.js file
- Added .gitignore for Node.js project

## Architecture Notes
- The application uses a JSON file for data persistence (db.json)
- Orders are stored in-memory and reset on server restart
- Telegram bot polling is used for receiving updates
- Static files are served from the root directory
- CORS is enabled to allow cross-origin requests
