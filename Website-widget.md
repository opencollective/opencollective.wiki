# List of collectives you are supporting

Just add this script where you want to show the list of collectives you are backing:

    <script src="https://opencollective.com/:username/widget.js"></script>

E.g. http://polycode.co.uk

![](https://cl.ly/01082x0W042G/Screen%20Shot%202017-02-27%20at%205.22.09%20PM.png)

# Backers and sponsors of a collective

Just add this script before the `</body>` tag.

    <script src="https://opencollective.com/:collective/banner.js"></script>

where `:collective` is the slug of your collective, e.g. `hoodie ` for https://opencollective.com/hoodie.

## Preview
- http://apex.run/#links
![](https://cl.ly/3g2V3M200U2d/Screen%20Shot%202016-07-18%20at%204.34.48%20PM.png)
- Hoodie
![](https://cl.ly/0u3o1L272U3Q/Screen%20Shot%202016-07-13%20at%205.08.40%20PM.png)

## How to customize it?

This will use the default styling of your `h1` and `h2` on your page.
You can target them with CSS to customize them:

    #opencollective-banner h1 {
      color: black;
      /* etc. */
    }

## Examples in the wild

- http://apex.run/#links