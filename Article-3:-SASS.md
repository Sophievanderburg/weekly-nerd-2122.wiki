One of my favorite things to do while developing is CSS. So once Chanel told me about Sass, I got curious. And I wanted to research it. If you open the sass website, the first thing you see (apart from those amazing glasses) is ‘CSS with superpowers’. This must be good. But is it really that good?

### What is Sass
SASS (Syntactically Awesome Stylesheets) is a CSS pre-processor that makes writing CSS much more powerful.
SASS will compile your code and generate the CSS output a browser can understand.

### What are the advantages?
- Almost all framework support SASS
- SASS is more maintainable
- SASS is more readable
- SASS is more extensible
- It is compatible with traditional CSS: You do not have to change the way you write code!
- SASS has so much nice function to use like

### Examples of what SASS can do
**Variables**
```
$blue: #004BB4;

h1 {
  color: $blue;
}
```

**Mixins**
```
@mixin default-type {
  margin-bottom: 20px;
  font-size: 14px;
  line-height: 1.5;
}

p {
  @include default-type;
}

a {
  @include default-type;
}
```


**Loops**
```
@for $i from 1 through 3 {
  ul:nth-child(3n + #{$i}) {
    background-color: lighten(#036, $i * 5%);
  }
}
```

**Nesting**
```
ul {
display:flex;
  li{
    padding: 1em;
  }
}
```

### Are there any drawbacks?
I could not find many drawbacks about sass to be honest. One that I found is that it takes a little time to use sass as you need to learn about the feature you can use. But everything takes a little time to learn. If that was a valid reason for everything in life, I would not even be writing this article because I would not be able to read or write.

### Conclusion
Well… Yes. It really is that good as they say it is.

### Sources
- https://sass-lang.com/ 
- https://blog.bitsrc.io/4-reasons-to-use-sass-in-your-frontend-project-bce88631c602 
- https://www.mugo.ca/Blog/7-benefits-of-using-SASS-over-conventional-CSS 
- https://alistapart.com/article/why-sass/ 
- https://medium.com/@anshurajlive/the-ultimate-power-of-sass-scss-e1036c273fde 
- https://www.javatpoint.com/sass-advantages-and-disadvantages
