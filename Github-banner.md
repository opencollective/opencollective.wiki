With the Github banner, you can automatically add backers and sponsors to the README.md of your Github repository. See an example here: https://github.com/apex/apex#backers.

1. Go to https://opencollective.com/:yourcollective/banner.html
2. Copy the HTML in your clipboard
3. Paste the HTML in your `README.md` file.
4. Add those badges [![OpenCollective/backers](https://opencollective.com/apex/backers/badge.svg)](#backers)
[![OpenCollective/sponsors](https://opencollective.com/apex/sponsors/badge.svg)](#sponsors) at the top of your `README.md` file 
:

```markdown
[![OpenCollective](https://opencollective.com/yourcollective/backers/badge.svg)](#backers) 
[![OpenCollective](https://opencollective.com/yourcollective/sponsors/badge.svg)](#sponsors)
```

Example: https://github.com/parcel-bundler/parcel/pull/228/files

## How does it work?

Our server returns 1px transparent images for all spots that are still empty. Whenever there is a new backer or a new sponsor, we return the avatar or logo in the right position. There is just a few minutes of delay because Github caches the images.