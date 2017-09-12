Just add this script:

```
<script src="https://opencollective.com/:collectiveSlug/banner.js"></script>

```

where `:collectiveSlug` is the slug of your collective, e.g. `apex` for <https://opencollective.com/apex>.

### Examples:

-   <http://apex.run/#links> ![](https://cl.ly/3g2V3M200U2d/Screen%20Shot%202016-07-18%20at%204.34.48%20PM.png)

### How to customize it?

This will use the default styling of your `h1` and `h2` on your page. You can target them with CSS to customize them:

```
#opencollective-banner h1 {
  color: black;
}

```

Show next events
----------------

```
<script src="https://opencollective.com/:collectiveSlug/events.js" width="500"></script>

```

Example:

For backers and sponsors
========================

To show the list of collectives that you are backing on your website, just add this script:

```
<script src="https://opencollective.com/:username/widget.js"></script>

```

E.g. [http://polycode.co.uk](http://polycode.co.uk/)

![](https://cl.ly/01082x0W042G/Screen%20Shot%202017-02-27%20at%205.22.09%20PM.png)