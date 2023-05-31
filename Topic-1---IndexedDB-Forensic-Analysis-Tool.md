**Problem Definition:** The dependency on electronic services is increasing at a rapid rate in every aspect of our daily lives. Every day, a substantial amount of data is left in both desktop and web-based applications [1]. As the size and the sophistication of stored data increases, so does the complexity of the technology that handles it. Consequently, forensic investigators are facing challenges in constantly adapting to emerging technologies. One of these emerging technologies is IndexedDB storage of web browsers. There is not adequate tool support or guidance on the investigation of IndexedDB for digital investigations, which is making the process weak and faulty [2,3].  
  
**Project Definition:** In the scope of this project, the efficacy of emerging client-side technology, namely IndexedDB, will be scrutinized for forensic value, practices of extraction, processing, presentation, and verification. Due to time limitations, the project will be limited to Firefox browser. A set of use cases will be designed as the treatment to populate artifacts in the IndexedDB storage. These use cases will be determined based on the expected user interactions with popular websites. Subsequently, a digital investigation tool will be developed to extract data, process it, and present in a web platform for the forensic investigators. A time frame analysis will be performed by processing, isolating, and sorting collected information based on the time indicated in their record fields. Composition times, event starting times, and time stamps that are obtained from their corresponding records will be added to a MySQL database and sorted with SQL queries based on their time related fields.
  
**Scope:** 
* Data will be cleaned and reset in IndexedDB storage.
* New data will be populated in IndexedDB storage.
* The files, where IndexedDB data is stored, will be identified.
* The identified files will be parsed, and meaningful information will be extracted with PHP's file and string functions.
* A MySQL traditional transactional database will be designed based on the structure of the artifacts.
* Extracted data will be saved to the MySQL database.
* SQL Queries will be used to query data and show reports to the investigators in HTML pages.
    
**References:**  
1) Paligu, F. and Varol, C., 2022. Browser Forensic Investigations of Instagram Utilizing IndexedDB Persistent Storage. Future Internet, 14(6), p.188.  
2) Paligu, F. and Varol, C., 2022. Microsoft Teams desktop application forensic investigations utilizing IndexedDB storage. Journal of Forensic Sciences, 67(4), pp.1513-1533.  
3) Paligu, F. and Varol, C., 2020. Browser forensic investigations of whatsapp web utilizing indexeddb persistent storage. Future Internet, 12(11), p.184.  
  
**Decomposition:**  
  
[IndexedDB Project Topic Decomposition](https://github.com/fpaligu/CapstoneDesignDemo/wiki/IndexedDB-Project-Decomposition)  