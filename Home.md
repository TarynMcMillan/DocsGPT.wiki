# Welcome to the DocsGPT Wiki!

We encourage you to visit our [new wiki](https://docs.docsgpt.co.uk/) for detailed documentation, guides, and resources.  

## Quick Start Guide

### Launching Web App
**Important:** Make sure you have Docker installed.

1. Clone the repository using the following URL: https://github.com/arc53/DocsGPT.git.
2. Create an ```.env``` file in your root directory and set your ```OPENAI_API_KEY``` using your OpenAI API key.
3. Run ```docker-compose build && docker-compose up```.
4. Navigate to http://localhost:5173/.

**Note:** To stop, run ```Ctrl + C```.

### Installing Chrome Extension

1. In the **DocsGPT GitHub** repository, click on the **Code** button and select **Download ZIP**.
2. Unzip the downloaded file to a location you can easily access.
3. Open the Google Chrome browser and click on the three dots menu in the upper right corner.
4. Select **More Tools** and then **Extensions**.
5. Turn on the **Developer Mode** switch in the top right corner of the **Extensions** page.
6. Click on the **Load Unpacked** button.
7. Select the **Chrome** folder where the DocsGPT files have been unzipped (```docsgpt-main > extensions > chrome```).
8. The extension should now be added to Google Chrome and can be managed on the **Extensions** page.
9. To disable or remove the extension, simply turn off the toggle switch on the extension card or click the **Remove** button.

