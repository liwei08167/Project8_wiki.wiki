## Summary
In this section we will compare our Todo App with the other one: “http://todolistme.net/” by using the **Chrome DevTools Audit**.

## Competitor's Todo App 

##Overall score
![audit result](https://i.ibb.co/ns6B7ks/Screen-Shot-2019-12-07-at-20-58-10.png)

The competitor’s Todo app is packed with more interactive features compared, however when we run the audit test and the score shows relative low score on all aspects.

### What should be improved

![performance result](https://i.ibb.co/VmQZhNb/Screen-Shot-2019-12-07-at-21-00-04.png)

1. Most performance measurements are alerting, especially Speed Index ,which shows how quickly the contents are visibly populated. 

- We need to optimise content efficiency as well as prioritising the display of content that relates to the current user action. 

- We also found the site loads third-party like Facebook and twitter, which slows page loading times. The can be improved by adopting approaches like lazy loading. Additionally, code-splitting the JS codes and pre-loading the most necessary file at the beginning might help too. 

![Best Practice](https://i.ibb.co/56Z7fW5/Screen-Shot-2019-12-07-at-21-33-29.png)

2. This app is not really secure to use and will need some changes with this aspect.

- Using HTTPS prevents intruders from tampering with or listening in on the communication between the site and users. 
- Javascript libraries with known vulnerabilities are used.

![SEO](https://i.ibb.co/NWt1hn3/Screen-Shot-2019-12-07-at-21-52-37.png)

3. **SEO**:

- Without a viewport meta tag, then the page will be rendered on mobile as on desktop. 

- The fonts  are too small to read and clickable elements are too close together. Overall, it’s not mobile-friendly.  

4. **Accessibility and PWA**

- The site should have better colour contrast design in terms of background/foreground, the use of duplicated same ID in html is also a bad practice, and the form elements should have associated labels. html should include a lang tag to improve the interpretation of content in different locations. 

- Add a service worker to the app. 

- Include a manifest.JSON file to lets users add app to their homescreen and increase the engaging rate.

- Include a meta tag in the index.html file referring to the theme color.







 
