# Pioneex Accessx 
### AccessX is an end-to-end accessibility testing platform combining AI-powered automation, guided manual testing, and compliance-ready reporting to ensure complete accessibility coverage across real user journeys, forms, and authenticated pages.

Accessible websites not only expand your reach to a larger portion of the population, but are also a legal requirement in many countries. For example see: [https://pioneex.com/](https://pioneex.com/) 
Read about [Web Accessibility Compliance in Australia](https://www.linkedin.com/pulse/web-accessibility-compliance-australia-pioneexai-mr9dc?trackingId=u8HsaWOIdMKpq1IVQFwE%2Fg%3D%3D) and similar regulations are there for USA and most of the countries. This tool helps in achieving compliance.

Get your website evaluated with complete compliance reports. Choose option to Engage us or Do It Yourself using AccessX, a best-in class tool.

## OPTION-1: Engage us, request for FREE Pilot testing 
### No installation, get site evaluation done with comprehensive and compliance reports.
* Just request using form at: [https://pioneex.com/](https://pioneex.com/accessx.php)
or
* Email us at: accessx@pioneex.com


## OPTION-2 : Do it yourself (DIY)
### Evaluate and generate compliance reports for your website yourself using AccessX, experience the excellence. Need any support? Reach us at: accessx@pioneex.com
## Getting Started
### Install
1. Download [pioneex-accessx-windows-0.0.1.zip](https://github.com/pioneex-accessx/pioneex-accessx-windows/releases/download/0.0.1/pioneex-accessx-windows-0.0.1.zip) (for windows) [pioneex-accessx-macOS-0.0.1.zip](https://github.com/pioneex-accessx/pioneex-accessx-windows/releases/download/0.0.1/pioneex-accessx-macOS-0.0.1.zip) (for macOS), (Linux version to be available soon) from this page.
2. Extract the content in a folder.
3. Goto extracted folder
<img width="527" height="380" alt="image" src="https://github.com/user-attachments/assets/95a3a253-5de8-437a-af36-e0eec69951aa" />

5. Double click or run accessx.exe to start the accessx server
6. Once started goto any browser and access http://localhost:5000
7. It will show you the report dashboard which will be showing zeros at first.
<img width="944" height="469" alt="image" src="https://github.com/user-attachments/assets/75a9c7ef-05fb-46eb-b802-d95c293eb4ba" />



### Web Accessibility Test
1. To test any website, click on : "Test Execution" button (top left at homepage  http://localhost:5000)
<img width="940" height="466" alt="image" src="https://github.com/user-attachments/assets/64eacb3d-fe79-408c-9603-89896f8d7288" />

2. Goto Config section and click "Open" (login/init section is optional, until page need to accept cookies or login, see Help section).
3.  It will open the config edit area. (be careful in editing it).
4. Must update the:

start_url : the  website url to test

url_prefix: it to avoid to test the external links from your website, value will be your website root url. Most cases same as start_url

max_pages: maximum number of page to test. For initial test keep this number less. Full test of website, value can be upto 300.


Example:

 ``` start_url: 'https://pioneex.com/'```

  ```url_prefix: 'https://pioneex.com/'```

  ```max_pages: 3```



<img width="951" height="407" alt="image" src="https://github.com/user-attachments/assets/6584a25c-9add-40ae-93bf-26581b4e6ad5" />

5.  Click on save button to save config and Back button to go to Test Execution Page.
6. Next goto Discover section and click Open
7. On Discover page, click: Start Discovery
<img width="949" height="398" alt="image" src="https://github.com/user-attachments/assets/a53f4ab6-16fc-496e-aafb-e59755cbc761" />

8. It will launch new browser window and start the discovery. Once all pages discovered the newly launched browser will close itself. Once newly open browser closed. Click on "Finish/Stop" button to complete the Discovery.
9. Go "Back" to Test Execution" page
10. In Test Pages section, click Open button, It will take you to "Test Pages"
<img width="956" height="400" alt="image" src="https://github.com/user-attachments/assets/806ffe7f-b3ee-4649-ae97-7fd651fd8a08" />

12. At Test Pages, click "Start page testing to start the test.
13. It will launch the browser to test the pages. Once all the pages tested, it will close the newly launched browser.
14. Once test complete and newly launched browser closed, click on "Finish/Stop" button to complete the test.
15. Once test completed, on top right of page click: Test Report to see the result of automated test.
<img width="955" height="475" alt="image" src="https://github.com/user-attachments/assets/e11b38ce-1a67-4731-8f78-0df5fd6dbce3" />

16. Click on the View buttons to explore the rest report of pages and complete the manual testing or non-tested cases.
17. You can change the My Product name title to change the name of product.
18. Goto to VPAT button (top-left), update the details by clicking on "Edit VPAT Details", update and save.
19. Click on Export VPAT (word) to generate your VPAT report in standard format using test report.
<img width="928" height="433" alt="image" src="https://github.com/user-attachments/assets/2d7e1a10-730d-4a94-9150-656243089e7c" />


