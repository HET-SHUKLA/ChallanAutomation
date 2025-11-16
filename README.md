# Challan Notification System

A React + TypeScript + Vite application that converts Excel files to JSON and sends WhatsApp notifications for traffic challans.

## Features

- 📄 Upload Excel files (.xlsx, .xls, .xlsm, .csv)
- 🔄 Convert Excel data to JSON format
- 📱 Extract mobile numbers from "Violator Contact" column
- 💬 Send WhatsApp messages with challan details
- 🎨 Modern, responsive UI

## Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# WhatsApp API Configuration
# Note: In Vite, environment variables must be prefixed with VITE_ to be accessible in the frontend
VITE_WHATSAPP_PHONE_NUMBER_ID=your_phone_number_id
VITE_WHATSAPP_ACCESS_TOKEN=your_access_token
VITE_WHATSAPP_TEMPLATE_NAME=hello_world
```

**Important:** 
- Get your `PHONE_NUMBER_ID` and `ACCESS_TOKEN` from Meta's WhatsApp Business API dashboard
- Replace `hello_world` with your approved WhatsApp template name (if different)
- All environment variables must be prefixed with `VITE_` to be accessible in Vite frontend

### 3. Run Development Server

```bash
npm run dev
```

## Excel File Format

Your Excel file should contain a column named **"Violator Contact"** with mobile numbers. The application will extract data from these columns:

- **Violator Contact** (required) - Mobile number
- **Name** / **Violator Name** / **Name of Violator** - Name of the violator
- **Amount** / **Challan Amount** / **Fine Amount** / **Total Amount** - Challan amount
- **Challan No** / **Challan Number** / **Challan ID** - Challan number
- **Date** / **Challan Date** / **Issue Date** - Date of challan
- **Violation** / **Violation Type** / **Offense** - Type of violation
- **Vehicle Number** / **Vehicle No** / **Registration No** - Vehicle registration number
- **Location** / **Place** / **Violation Location** - Location of violation

## Usage

1. **Upload Excel File**: Click on the upload area and select your Excel file containing challan data
2. **Review Extracted Data**: The application will automatically extract mobile numbers from "Violator Contact" column
3. **Send Messages**: 
   - Click "Send All Messages" to send WhatsApp notifications to all extracted contacts
   - Or click individual "Send" buttons to send messages one by one
4. **Check Console**: All JSON data is logged to the browser console for debugging

## WhatsApp API Setup

To use the WhatsApp messaging feature:

1. **Create a Meta App**:
   - Go to [Meta for Developers](https://developers.facebook.com/)
   - Create a new app and add WhatsApp product
   - Follow the setup wizard

2. **Get Access Token**:
   - Get your permanent access token from the app dashboard
   - Add it to `.env` as `VITE_WHATSAPP_ACCESS_TOKEN`

3. **Get Phone Number ID**:
   - In the WhatsApp API setup, find your Phone Number ID
   - Add it to `.env` as `VITE_WHATSAPP_PHONE_NUMBER_ID`

4. **Create Template** (Optional):
   - If using template messages, create and approve a template in Meta Business Manager
   - Update `VITE_WHATSAPP_TEMPLATE_NAME` with your template name
   - The app will fallback to text messages if template fails

## Message Format

The WhatsApp message includes:
- Violator Name
- Challan Number
- Date
- Vehicle Number
- Violation Type
- Location
- Challan Amount

## Troubleshooting

- **No mobile numbers found**: Ensure your Excel file has a column named exactly "Violator Contact"
- **Messages not sending**: Check your `.env` file and ensure all credentials are correct
- **Template errors**: The app will automatically fallback to text messages if template API fails

## Build for Production

```bash
npm run build
```

## Technologies Used

- React 19
- TypeScript
- Vite
- xlsx (for Excel parsing)
- axios (for HTTP requests)
- WhatsApp Business API
