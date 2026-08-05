# universe-phantom-api-integration
UniVerse Pick BASIC phantom (batch) process integrating ERP customer data with Billtrust B2B accounts receivable and payment APIs. Demonstrates MAINT.LOG-driven change detection, MultiValue data processing, UniVerse UDO (JSON), and API-based create, update, exclusion, and delete workflows.

# Project Structure
- `/phantom` – Batch (phantom) processing logic  
- `/api` – API integration layer handling HTTP requests and payload construction  

# API Layer Highlights
- Uses UniVerse UDO for JSON-based API calls (GET / PUT)  
- Uses cURL execution for DELETE operations (real-world compatibility handling)  
- Supports batching, retry logic, and large payload processing  

# What This Demonstrates
- Phantom (batch) job design in UniVerse  
- Change detection using MAINT.LOG  
- Multi-value data processing (dynamic arrays)  
- API integration using UniVerse UDO (JSON handling)  
- Business rule evaluation (inclusion, exclusion, delete logic)  
- Error handling, logging, and notification workflows  

# How It Works
1. Selects customer records based on configurable criteria  
2. Uses MAINT.LOG to detect changes in customer financial data  
3. Evaluates business rules to determine:  
   - Inclusion (allow payments)  
   - Exclusion (block payments)  
   - Delete (remove from API lists based on state transitions)  
4. Builds request payloads using multi-value arrays  
5. Sends batch API requests (PUT / DELETE)  
6. Logs results and sends notifications on errors or completion  

# Technical Highlights
- **Language:** UniVerse (Rocket UniVerse)  
- **Data Model:** Multi-value database structures  
- **Integration:** REST-style API using UniVerse UDO (JSON)  
- **Processing Type:** Phantom (scheduled batch job)  
- **Configuration:** Control-record driven (environment-aware, no code changes required)  

# Key Design Patterns
- Change Data Capture via log file inspection  
- State-driven processing (flag transitions trigger actions)  
- Batch aggregation for API efficiency  
- Environment-based configuration (DEV / TEST / PROD)  
- Idempotent processing to prevent duplicate actions  
