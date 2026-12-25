
# Contact Management Application

A responsive Contact Management application built using React, HTML, and CSS. Users can submit contact information through a form and view submitted records in a dynamic table.

## Features

- Responsive design for desktop, tablet, and mobile.
- Modern and user-friendly contact form.
- First Name and Last Name fields.
- Email Address validation.
- Phone Number field.
- Message field.
- Form submission with validation.
- Dynamic contact listing in table format.
- Add Contact button to navigate back to the form.
- Multiple contact submissions supported.
- Contact count display.

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend framework |
| JavaScript | Application functionality |
| HTML5 | Application structure |
| CSS3 | Styling and responsive layout |
| Vite | Development server and build tool |
| npm | Package management |

## Project Structure

```text
contact-app/
│
├── public/
│
├── src/
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
└── README.md
```

## Prerequisites

Install the following before running the application:

- Node.js
- npm
- Visual Studio Code (recommended)

Verify installation:

```bash
node -v
npm -v
```

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
```

### 2. Navigate to the project directory

```bash
cd contact-app
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

### 5. Open the application

Navigate to:

```text
http://localhost:5173/
```

## Application Workflow

### Screen 1: Contact Form

Users can enter:

- First Name
- Last Name
- Email Address
- Phone Number
- Message

Click **Submit Contact** to submit the form.

### Screen 2: Contact List

After successful submission:

- The application navigates to the Contact List screen.
- Submitted contact information appears in a table.
- Total contact records are displayed.
- Click **Add Contact** to create another contact.

## Responsive Design

The application supports:

- Desktop screens
- Laptop screens
- Tablets
- Mobile devices

## Available Commands

| Command | Description |
|---|---|
| npm install | Install dependencies |
| npm run dev | Start development server |
| npm run build | Create production build |
| npm run preview | Preview production build |

## Data Storage

Currently, contact records are maintained using React state.

**Note:** Contact records are temporary and will be cleared when the browser is refreshed.

Future enhancements can include:

- SharePoint List integration
- Microsoft Dataverse integration
- Database connectivity
- Edit and Delete contact functionality
- Search and pagination

## License

This project is intended for learning and development purposes.
