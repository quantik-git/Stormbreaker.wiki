# Stormbreaker Essentials:
Stormbreaker Essentials are a bundle of essential components such as images, articles, quotes, etc.. \
These will be the most used components and their prefixes all start with `stormbreaker`.

## Stormbreaker Article
Generates a `article` with a `title` and a `p` tag. \
**Atom Prefix:**
```
Stormbreaker-article
```
**HTML Code:**
```HTML
<article class="flexCol" aria-labelledby="title1" aria-describedby="text1">
  <h1 id="title1" class="flexCenter">Title</h1>
  <p class="flexCenter" id="text1"></p>
</article>
```
**Example:** \
![Basic Template](https://raw.githubusercontent.com/quantik-git/framework/WIP/imgs/Article.PNG)

---
## Stormbreaker Image
Generates a `figure` with `img` and `figcaption`. \
**Atom Prefix:**
```
Stormbreaker-img
```
**HTML Code:**
```HTML
<figure>
  <img src="" alt="Hot air balloons">
  <figcaption class="flexCenter">Caption</figcaption>
</figure>
```
**Example:** \
![Sidebar-left](https://raw.githubusercontent.com/quantik-git/framework/WIP/imgs/Img.PNG)

---
## Stormbreaker Quote
Generates a `blockquote` with a `q` tag inside. \
**Atom Prefix:**
```
Stormbreaker-quote
```
**HTML Code:**
```HTML
<blockquote class="flexCenter">
  <q>He Thought It And He Said It</q>
</blockquote>
```
**Example:** \
![Sidebar-right](https://raw.githubusercontent.com/quantik-git/framework/WIP/imgs/Quote.PNG)

---
## Stormbreaker Fieldset
Generates a `fieldset` with a `legend` and a `input` tag. \
**Atom Prefix:**
```
Stormbreaker-fieldset
```
**HTML Code:**
```HTML
<fieldset>
  <legend>Name</legend>
  <input type="text" name="" value="" placeholder="" aria-required="true" required>
</fieldset>
```
**Example:** \
![Sidebar-right](https://raw.githubusercontent.com/quantik-git/framework/WIP/imgs/Fieldset.PNG)

---
## Stormbreaker Input
Generates a `input` tag with the `aria-required` attribute. \
**Atom Prefix:**
```
Stormbreaker-input
```
**HTML Code:**
```HTML
<input type="text" name="" value="" placeholder="" aria-required="true" required>
```
**Example:** \
![Sidebar-right](https://raw.githubusercontent.com/quantik-git/framework/WIP/imgs/Input.PNG)

---
## Stormbreaker Form
Generates a `article` with a `title` and a `form` tag. \
**Atom Prefix:**
```
Stormbreaker-form
```
**HTML Code:**
```HTML
<article class="" aria-labelledby="hdr1">
  <header class="" aria-labelledby="hdr1">
    <h4 id="hdr1">Form</h4>
  </header>
  <form class="" action="index.html" method="post" title="Form">
    
  </form>
</article>
```
**Example:** \
![Sidebar-right](https://raw.githubusercontent.com/quantik-git/framework/WIP/imgs/Forms.PNG)
