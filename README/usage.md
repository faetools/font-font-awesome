Import the module in the site's configuration, and have the page's head render `head/css` of module-css-bundler:

```yaml
module:
  imports:
    - path: github.com/faetools/font-font-awesome
```

Then name an icon in any page, alone or followed by text:

```
{{< icon heart />}}
{{< icon github >}}the code{{< /icon >}}
{{< icon "fab fa-github" />}}
```

A template gets the classes of an icon from the partial `font-awesome/classes`:

```html
<i aria-hidden="true" class="{{ partial "font-awesome/classes" "github" }}"></i>
```
