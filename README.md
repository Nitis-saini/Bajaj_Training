Document Processing Workflow – DocVu Application
When a customer applies for a loan, multiple documents are submitted for verification and processing. These documents pass through different services before the final results are available in the DocVu application.
1. BRD (Business Requirement Document) 
The BRD or agreement defines how documents will be received and transferred from the client's system to our system.
Common file transfer methods:
SFTP (Secure File Transfer Protocol): Files are securely transferred from the client's server to our server.
API (Application Programming Interface): Files are sent directly through API requests.
Documents may include PDF, ZIP, XML, and other supported formats.
2. Document Processing Services
1. Download Service
Checks whether any new files are available at the specified server path.
Downloads the available files (ZIP, PDF, XML, etc.).
Stores the downloaded files on the application server.
2. Order Generation Service
Processes the received files.
Combines the documents into a single PDF, where applicable.
Generates or assigns a unique loan number to identify the application/order.
3. OCR (Optical Character Recognition) Service
Reads all pages of the PDF documents.
Extracts text and relevant information from the documents.
Stores the extracted text and page-level information in database tables.


4. Indexing Service
Uses ML (Machine Learning) models to classify documents based on the extracted page text.
Identifies document types, such as PAN, Aadhaar, bank statements, salary slips, etc.
Returns classification results in JSON format.
5. Splitting Service
Splits the combined PDF into separate documents or sections based on the indexing results.
Separates individual document types from the larger PDF.
6. Data Extraction Service
Extracts important information from the classified documents.
For example, name, pan no, account number, loan details etc.
Stores the extracted information in the database.
7. Workflow Service
Manages the overall document processing workflow.
Controls the execution and coordination of different services.
Tracks processing status and ensures that each stage is completed.
8. DocVu Application
DocVu is the main application through which users access the processed documents and results.
Displays uploaded documents, classified document types, extracted information, and processing status.
Makes the final processed information available to users.
