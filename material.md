![image](https://user-images.githubusercontent.com/11244067/27505521-ec7d0172-5877-11e7-8d06-08daddeb6b1d.png)
---

References:
- https://colorlib.com/wp/html-admin-templates/

---
---

- Change the progress bar to a small line (probably on bottom of the page or below the headbar):
  - **Google+** uses it, when you click on a post
  - **Github** has a similar feature too
  - **Youtube** has this feature too

![image](https://user-images.githubusercontent.com/11244067/27264967-da658a3c-5461-11e7-851f-9581d23dcd25.png)
![image](https://user-images.githubusercontent.com/11244067/27323365-b0bfdac2-5577-11e7-8ebe-7e43076a14c3.png)

Youtube code:
```html
<div id="progress" class="" style="transition-duration: 300ms; width: 70%;">
    <dt></dt>
    <dd></dd>
</div>
```
```css
#progress{
    position: fixed;
    z-index: 2147483647;
    top: 0;
    left: -6px;
    width: 0%;
    height: 2px;
    background: #b91f1f;
    border-radius: 1px;
    transition: width 500ms ease-out,opacity 500ms linear;
    transform: translateZ(0);
    will-change: width,opacity;
}
```

---

- HeadBar:
  - [materialize](https://themeforest.net/item/materialize-material-design-admin-template/11446068)
    - ![image](https://user-images.githubusercontent.com/11244067/27265014-ef347030-5462-11e7-8e8f-f1442683ea4e.png)
  - https://dribbble.com/
    - ![image](https://user-images.githubusercontent.com/11244067/27265195-80d2c9ca-5467-11e7-840b-ede7d19a9e56.png)
  - [quirk](https://themeforest.net/item/quirk-bootstrap-admin-template/12189223)
    - ![image](https://user-images.githubusercontent.com/11244067/27273116-f8454078-54a3-11e7-9601-293264f10742.png)
---

- SideBar:
  - [material](https://themeforest.net/item/material-admin-bootstrap-admin-html5-app/10646222)

![image](https://user-images.githubusercontent.com/11244067/27265039-0daf9be2-5464-11e7-9054-09141c43654a.png)

---

- Re-style the Video thumbs:
  - https://dribbble.com/

![image](https://user-images.githubusercontent.com/11244067/27265134-5f79eed0-5466-11e7-912f-cd7e6ce7bf40.png)