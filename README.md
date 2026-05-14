# IntelliAudit

IntelliAudit is a modern, responsive web application designed to help users upload, analyze, and audit tabular datasets (CSV files) directly in their browser. Built with a focus on data quality, it provides a comprehensive pipeline to detect anomalies, missing values, and duplicates, empowering users to perform high-level data cleansing before moving on to advanced machine learning tasks.

## 🚀 Features

- **Blazing Fast Client-Side Processing**: Datasets are parsed entirely in the browser using [PapaParse](https://www.papaparse.com/), ensuring your data remains private and the application stays incredibly fast.
- **Data Upload & Preview**: Drag-and-drop interface for uploading `.csv` files, coupled with an instant tabular preview of the raw data.
- **Audit Dashboard**: A high-level analytics dashboard powered by [Recharts](https://recharts.org/) that instantly visualizes critical metrics:
  - Total row counts
  - Missing values by column
  - Duplicate row identification and ratio
- **Data Cleansing Pipeline**: An intuitive, multi-step workflow covering Missing Values detection, Duplicate removal, applied Cleaning Actions, and a final Audit Report.
- **Beautiful UI/UX**: Designed using modern web aesthetic principles, featuring dynamic hover effects, smooth transitions, and full Light/Dark mode support.

## 🛠️ Tech Stack

- **Framework**: React 19 powered by Vite
- **Routing**: React Router v7
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Data Parsing**: PapaParse
- **Visualizations**: Recharts

## 📦 Getting Started

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) (v18 or higher) installed on your machine.

### Installation

1. Clone the repository (or download the source):
   ```bash
   git clone <repository-url>
   cd IntelliAudit-main
   ```

2. Install the dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to `http://localhost:5173/` to use the application.

## 📂 Project Structure

```text
src/
├── contexts/       # Global state management (DatasetContext, ThemeContext)
├── layouts/        # Shared layouts (DashboardLayout)
├── pages/          # Application views (Home, Upload, Dashboard, Preview, etc.)
├── App.jsx         # Main application router
├── index.css       # Tailwind entry point and global styles
└── main.jsx        # React DOM rendering entry point
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

## 📄 License

This project is open-source and available under the MIT License.
