# Foam Kraft website

A static online shop for Foam Kraft yoga mats. There is no server and no build step. Orders are sent as a WhatsApp message.

## Put it online with GitHub Pages

1. Create a new public repository on GitHub, for example `foamkraft`.
2. Choose **Add file > Upload files**, drag in everything from this folder, and commit.
3. Open **Settings > Pages**. Under **Branch** choose `main` and `/ (root)`, then save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/foamkraft/`.

## Change prices, sizes or the WhatsApp number

Open `index.html` and search for `SHOP SETTINGS`.

- `whatsapp`: country code and number, digits only
- `sizes`: name, length in cm, width in cm
- `price`: one price per size, in the same order as `sizes`

The prices and specifications are placeholders. Replace them before you start selling, and remove the line that begins "Prices, sizes and thicknesses shown are samples".

## Photo credit

Practice photos by [Margaret Young on Unsplash](https://unsplash.com/@wildsoulmagsyogi), used under the Unsplash License.
