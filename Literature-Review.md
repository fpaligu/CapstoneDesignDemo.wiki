
##  Review of Prior Work on Persistent Storage and IndexedDB
  
  
The major source of information on the IndexedDB implementation is the specification shared by W3C (28). A few studies shared information on the implementation of the technology and gave limited insight into its forensic value (36). However, to the best of our knowledge, no single study comprehensively discusses the implementation details of IndexedDB for different browser vendors across various operating system platforms and the utilization of the technology to the web forensic analysis. Even though several studies addressed the performance of IndexedDB (20), most of the existing studies on the IndexedDB focused on the security aspects of the technology (37).  
  
Bhattacharya and Gwizdka (36) developed a tool called YASBIL (Yet Another Search Behavior Interaction Logger). The tool took advantage of Mozilla Firefox browser extensions and the WordPress plugin to collect information from IndexedDB storage. As browser extension was available for users, the WordPress plugin was required to be installed in a central data repository. The tool was beneficial for the user to obtain data from its own browser. However, this is not the case for forensic investigators who are required to bypass the SOP (Same Origin Policy) of web browsers (38).  
  
Al-Shaikh and Sleit (20) made a comparison of IndexedDB performance Google Chrome, Mozilla Firefox, Internet Explorer, and Opera web browsers. The comparison was based on a set of operations including the execution of commands that created databases on top of reading, writing, and deleting data in the IndexedDB storage. The study determined Internet Explorer as the top performance browser followed by Mozilla Firefox, Opera, and Google Chrome. The work was beneficial as it conducted actual operations on the web browsers. However, the forensic aspect of the storage was not covered.  
  
Other researchers (16, 37, 41) provided valuable information on IndexedDB; however, information on the implementation details is limited. Specifically, the locations and file types used by Firefox and Chrome browsers were discussed, while the file structures, naming schemas, and the details of different operating systems were not studied. Additionally, as IndexedDB 2.0 specifications were released by W3C in January 2018, the specifications in the studies were already outdated. For example, the locations of the storage files given for the two browsers in the previous studies do not remain the same as before.
Singh and Singh (42) performed a specific study on the forensics of the Windows 10 Cortana. The study focused only on the user interaction with Windows Cortana, which was recorded in the Windows Edge’s IndexedDB storage file, IndexedDB.edb. Therefore, this work did not provide the specifics of the IndexedDB technology.  
  
As discussed in the limited cases, the existing implementations of web investigation tools are utilized to provide insights on the IndexedDB contents of the websites. However, these implementations are insufficient for detailed IndexedDB analysis as the target investigation functions are only implemented as supplementary extensions to different properties of the targeted applications. Also, with the release of the Indexed Database (commonly referred to as IndexedDB) API 2.0, a recent change in the implementation specifications has left many applications outdated and incomplete, although some applications partially provide insights on the IndexedDB contents of the websites exist (43).  
  
As the IndexedDB technology has not been yet implemented to its fullest for most of the popular websites, the application and implementation details that the existing studies discussed are limited. Furthermore, no tool that specifically targets the artifacts of the technology is publicly available yet. Although the widely used forensic tools such as FTK, Encase, Autopsy can read the random bits of the IndexedDB SQLite files, they do not provide a specific protocol to decode the contents in IndexedDB files. The same argument can be made for SQLite tools as well. Therefore, it is necessary to employ further updated forensic analysis functionalities that can help comprehensively extract latent information from the latest web storage technology.  
  

16. Kimak S, Ellman J. The role of HTML5 IndexedDB, the past, present and future. In: 2015 10th International Conference for Internet Technology and Secured Transactions (ICITST). IEEE; 2015:379-383. doi:10.1109/ICITST.2015.7412126  
...  
20. Al-Shaikh A, Sleit A. Evaluating IndexedDB performance on web browsers. In: 2017 8th International Conference on Information Technology (ICIT). ; 2017:488-494. doi:10.1109/ICITECH.2017.8080047.  
...  
28. W3C (World Wide Web Consortium). https://www.w3.org (accessed January 12, 2021).  
...  
36. Bhattacharya N, Gwizdka J. YASBIL: Yet Another Search Behaviour (and) Interaction Logger. In: Proceedings of the 44th International ACM SIGIR Conference on Research and Development in Information Retrieval. ACM; 2021:2585-2589. doi:10.1145/3404835.3462800  
37. Kimak S, Ellman J, Laing C. Some Potential Issues with the Security of HTML5 IndexedDB. In: 9th IET International Conference on System Safety and Cyber Security (2014). Institution of Engineering and Technology; Manchester, United Kingdom, 2014 Oct 15-16. doi:10.1049/cp.2014.0971  
38. W3. Same Origin Policy. https://www.w3.org/Security/wiki/Same_Origin_Policy (accessed January 12, 2022).  

