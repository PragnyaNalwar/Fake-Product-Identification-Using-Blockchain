# Blockchain-Based Fake Product Identification System

## 1. Project Overview
This project is a **Blockchain-based Fake Product Identification System** designed to prevent counterfeiting in supply chains. It leverages the immutability of blockchain technology to store product details and digital signatures, ensuring that product data cannot be tampered with. Consumers and supply chain stakeholders (Suppliers, Retailers) can verify the authenticity of products by scanning QR codes and checking digital signatures against the blockchain records.

## 2. Technology Stack
The project uses a hybrid architecture combining a traditional web framework with blockchain technology.

*   **Frontend**: HTML, CSS, JavaScript (Jinja2 Templates)
*   **Backend**: Python (Flask Framework)
*   **Blockchain**: Ethereum (Local Blockchain via Ganache)
*   **Smart Contract**: Solidity (v0.8.11)
*   **Blockchain Interaction**: Web3.py
*   **Database**: SQLite (used for storing product images locally)
*   **Cryptography**: SHA-256 (for generating digital signatures)
*   **Utilities**: `qrcode` (for QR code generation), `pyzbar` (likely for QR reading, implied by `qrreader.py`)

## 3. System Architecture
The system consists of three main layers:

1.  **Application Layer (Flask)**: Handles user authentication, request processing, and serves the web interface. It acts as a bridge between the user and the blockchain.
2.  **Blockchain Layer (Ethereum)**: Stores critical data such as:
    *   User credentials (hashed/concatenated strings).
    *   Product details (ID, Name, Price, Manufacturer, Company).
    *   Digital Signatures (SHA-256 hash of barcode/product data).
    *   *Note: Data is stored in a concatenated string format within the smart contract state variables.*
3.  **Storage Layer (SQLite)**: Stores non-critical or heavy data like product images (`Database.db`).

## 4. Key Features & Modules

### 4.1. User Roles
The system supports four distinct user roles, each with specific permissions:
*   **Admin**:
    *   Full access to the system.
    *   Can add new products to the blockchain.
    *   Can view all users and products.
*   **Supplier**:
    *   Can login and view product details.
    *   Part of the supply chain verification process.
*   **Retailer**:
    *   Can login and view product details.
    *   Verifies products before selling to consumers.
*   **Consumer (User)**:
    *   Can sign up and login.
    *   **Verify Products**: Scan a product's QR code/Barcode to verify its authenticity.
    *   View product details if authentic.

### 4.2. Core Functionalities
*   **Registration & Login**: Secure login for all roles. Users are stored on the blockchain.
*   **Product Registration (Admin)**:
    *   Admin uploads product details and a barcode image.
    *   System generates a **Digital Signature** (SHA-256 hash) of the barcode.
    *   Product data + Digital Signature is stored on the Ethereum blockchain.
*   **QR Code Generation**: System can generate unique QR codes for products.
*   **Fake Product Detection (Authentication)**:
    *   Users upload/scan a product's barcode.
    *   System recalculates the hash (digital signature).
    *   It compares the calculated hash with the hash stored on the blockchain.
    *   **Match**: Product is **Authentic**.
    *   **Mismatch**: Product is **Fake/Counterfeit**.

## 5. Smart Contract Design (`CounterFeit.sol`)
The smart contract is simple and acts as a data store.
*   `user_details`: A single string variable storing all user data (concatenated).
*   `product_details`: A single string variable storing all product data (concatenated).
*   **Functions**:
    *   `setUserDetails(string)` / `getUserDetails()`: Set/Get user data.
    *   `setProductDetails(string)` / `getProductDetails()`: Set/Get product data.

## 6. Setup & Installation

### Prerequisites
*   Python 3.x
*   Ganache (for local Ethereum blockchain)
*   pip (Python package manager)

### Installation Steps
1.  **Install Dependencies**:
    ```bash
    pip install flask web3 qrcode opencv-python pyzbar
    ```
    *(Note: Check `Main.py` imports for exact requirements)*

2.  **Setup Blockchain**:
    *   Open **Ganache**.
    *   Create a workspace or use Quickstart.
    *   Update the `blockchain_address` in `Main.py` (e.g., `http://127.0.0.1:9545`).
    *   Deploy the `CounterFeit.sol` contract (using Remix or a deployment script).
    *   Update the `deployed_contract_address` in `Main.py` with the new contract address.
    *   Ensure `CounterFeit.json` (ABI) is present in the project directory.

3.  **Initialize Database**:
    *   Ensure `Database.db` exists. If not, you may need to create the `product` table (schema implied in `Main.py`).

4.  **Run the Application**:
    ```bash
    python Main.py
    ```

5.  **Access the App**:
    *   Open a browser and go to `http://127.0.0.1:5000`.

## 7. API Endpoints (Routes)
*   `/`: Home Page
*   `/AdminLogin`: Admin Login
*   `/Login`: User Login
*   `/SLogin`: Supplier Login
*   `/RLogin`: Retailer Login
*   `/Signup`: User Registration
*   `/AddProduct`: Add new product (Admin)
*   `/AuthenticateScan`: Verify product authenticity
*   `/ViewProduct`: List all products
*   `/ViewUsers`: List all users
