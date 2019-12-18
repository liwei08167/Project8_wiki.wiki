# Summary
In this section we will compare our Todo App with the other one: “http://todolistme.net/” by using the **Chrome DevTools Audit**.

## Contents
- Competitor's Todo App
  - [Overall score](https://github.com/liwei08167/Project8_wiki/wiki/Performance-Audit/_edit#overall-score)
  - [Performance](https://github.com/liwei08167/Project8_wiki/wiki/Performance-Audit/_edit#1-most-performance-measurements-are-alerting-especially-speed-index-which-shows-how-quickly-the-contents-are-visibly-populated)
  - [SEO](https://github.com/liwei08167/Project8_wiki/wiki/Performance-Audit/_edit#3-seo-improvements)
  - [Accessibility && PWA](https://github.com/liwei08167/Project8_wiki/wiki/Performance-Audit#4-accessibility-and-pwa-improvements)

- Our Todo App
  - [Overall](https://github.com/liwei08167/Project8_wiki/wiki/Performance-Audit#our-toto-app-audit-result)
  - [performance](https://github.com/liwei08167/Project8_wiki/wiki/Performance-Audit#1-performance)
  - [Best practice, SEO and Accessibility](https://github.com/liwei08167/Project8_wiki/wiki/Performance-Audit#2-best-practice-seo-and-accessibility-improvements)
  - [PWA](https://github.com/liwei08167/Project8_wiki/wiki/Performance-Audit#3-pwa-improvements)

- [In Conclusion](https://github.com/liwei08167/Project8_wiki/wiki/Performance-Audit#in-conclusion)

## Competitor's Todo App 

## Overall score
![audit result](https://i.ibb.co/ns6B7ks/Screen-Shot-2019-12-07-at-20-58-10.png)

The competitor’s Todo app is packed with more interactive features compared, however when we run the audit test and the score shows relative low score on all aspects.

### What should be improved

![performance result](https://i.ibb.co/VmQZhNb/Screen-Shot-2019-12-07-at-21-00-04.png)

### 1. **Most performance measurements are alerting, especially Speed Index ,which shows how quickly the contents are visibly populated.** 

- We need to optimise content efficiency as well as prioritising the display of content that relates to the current user action. 

- We also found the site loads third-party like Facebook and twitter, which slows page loading times. The can be improved by adopting approaches like lazy loading. Additionally, code-splitting the JS codes and pre-loading the most necessary file at the beginning might help too. 

![Best Practice](https://i.ibb.co/56Z7fW5/Screen-Shot-2019-12-07-at-21-33-29.png)

### 2. **This app is not really secure to use and will need some changes with this aspect.**

- Using HTTPS prevents intruders from tampering with or listening in on the communication between the site and users. 
- Javascript libraries with known vulnerabilities are used.

![SEO](https://i.ibb.co/NWt1hn3/Screen-Shot-2019-12-07-at-21-52-37.png)

### 3. **SEO improvements**:

- Without a viewport meta tag, then the page will not be rendered on mobile as on desktop, which dramatically decreases SEO.
  

### 4. **Accessibility and PWA improvements**

- The site should have better colour contrast design in terms of background/foreground, the use of duplicated same ID in html is also a bad practice, and the form elements should have associated labels. html should include a lang tag to improve the interpretation of content in different locations. 

- Add a service worker to the app. 

- Include a manifest.JSON file to lets users add app to their homescreen and increase the engaging rate.

- Include a meta tag in the index.html file referring to the theme color.


***

## Our Toto App Audit Result

![audit](https://i.ibb.co/ZxWkZqv/Screen-Shot-2019-12-07-at-21-59-27.png)

The lighthouse audit scores quite well in both Performance and Best Practices aspects, however there are a few improvement which can be made to our app too.

### 1. **Performance**

![performance](https://i.ibb.co/4mK3Rpr/Screen-Shot-2019-12-07-at-22-17-39.png)

Performance’s score very well and it is due to the fact that our ToDo app doesn’t need to load large scripts, images or third party ads/social widgets.

### 2. **Best Practice, SEO and Accessibility improvements**

- The form should have labels , which ensures the form controls are announced properly by screen reader for example. 

- Without a viewport meta tag, then the page will be rendered as how it would show on desktop. The fonts are too small to read and clickable elements are too close together. Our App should include a meta tag stating the viewport dimensions. Font sizes should be adjusted to fit with W3C web standards. 

### 3. **PWA improvements**

![PWA](https://i.ibb.co/SKS568y/Screen-Shot-2019-12-07-at-23-41-51.png)

The following suggestion can improve our Todo App’s PWA features:

- Including a service worker 
- Include a manifest.JSON file
- Adjusting the content size properly to match the width of the viewport
- Include a meta tag for match the browser address bar theme colour to your app.
- Include viewport meta tag to optimise app for mobile screens


## In Conclusion

Comparisons  | Competitor's Todo App     | Our Todo App
-------------|---------------------------|-------------------------------
Advantages   | Mobile version available  | Fast Loading
Advantages   |  Rich Features            | Simple to use                                        
Disadvantages| Slow to load              | It doesn't keep data beyond current browser session
Disadvantages| Security concerns         |
        





 
