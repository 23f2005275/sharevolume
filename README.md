# American Tower (AMT) Stock Shares Outstanding Viewer

This project provides a simple, single-page web application to display the maximum and minimum common stock shares outstanding for American Tower (AMT) or any other specified company via its CIK. The data is fetched live from the U.S. Securities and Exchange Commission (SEC) EDGAR API.

## Features

*   **Dynamic Data Display:** Fetches and displays the entity name, maximum, and minimum common stock shares outstanding.
*   **Filtering:** Only considers data for fiscal years greater than 2020.
*   **Default Company:** Defaults to American Tower (CIK: 0001053507) on page load.
*   **Custom CIK Lookup:** Supports dynamically fetching data for any company by providing its CIK in the URL query parameter (e.g., `index.html?CIK=0001018724`).
*   **Responsive Design:** Built with Tailwind CSS for a modern, responsive user interface.
*   **No Page Reload:** Updates content dynamically using JavaScript without requiring a full page reload.

## Technologies Used

*   **HTML5:** Structure of the web page.
*   **Tailwind CSS:** For styling and responsive layout.
*   **JavaScript (ES6+):** For fetching data from the SEC API, processing it, and dynamically updating the DOM.

## Setup and Usage

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-name>
    ```
2.  **Open `index.html`:** Simply open the `index.html` file in your web browser.

    *   It will automatically load data for **American Tower (AMT)**.

3.  **View Data for a Different Company:**
    *   Append `?CIK=<your_cik_number>` to the URL in your browser's address bar.
    *   **Example for Apple Inc. (CIK: 0000320193):**
        `file:///path/to/your/project/index.html?CIK=0000320193`
        (Replace `file:///path/to/your/project/` with the actual path to your `index.html` file if opening locally, or `http://localhost:port/` if served via a local server).

## Important Note on SEC API Access

The application fetches data directly from `https://data.sec.gov`. The SEC requires a descriptive `User-Agent` header for all requests. While this JavaScript code includes a placeholder comment regarding `User-Agent`, client-side `fetch` in browsers typically does not allow direct manipulation of this header. For robust compliance and to avoid potential CORS issues when running locally, consider serving this application via a simple local HTTP server or using a proxy (like AIPipe, as suggested) to handle API requests and properly set the `User-Agent` header on the server side.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
