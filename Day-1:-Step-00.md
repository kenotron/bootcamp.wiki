## The Web

A simple web page is rendered on the screen via the following steps

> There are many sub steps in this process, but these are the highlights

1. You instruct the browser which webpage you'd like to see
2. The browser looks up the site in a 'DNS Server'
  - This is like a big phone book for website server addresses (example.com == 93.184.216.34)
3. The browser asks the server to send over a specific page of the website `http://example.com` or `http://example.com/about.html`
  - If asked for a 'root' level address, most servers will return `'root'/index.html` 
4. The server sends the HTML file back to the browser
5. The browser starts to read the HTML file from the top to the bottom, *stopping any time that additional assets are required
  - CSS stylesheets
  - JavaScript files
  - Fonts
  - Images
6. Browser makes additional requests for each required asset
7. The server sends over addition assets
8. The browser parses those additional assets, and if they don't trigger additional file loads, the browser continues to load the page until it is completed.