# Mandur High School – District Level Games

Website for the district level Volleyball, Kabaddi and Muggula Poti (Rangoli) tournaments at Mandur High School.

## How to update the website

Almost everything you will want to change is in **one place**: open `index.html` and scroll to the section marked

```
✏️  EDIT ONLY THIS SECTION
```

There you can change:

| What | Setting |
|---|---|
| Registration deadline (countdown + auto-close of buttons) | `lastDate` |
| Google Form link | `forms` |
| Rules on each card | `rules` |
| Prize money | `prizes` |
| Important dates | `dates` |
| WhatsApp group link | `whatsappGroup` |
| Match schedule (fill on 12 Jan) | `schedule` |
| Banner slideshow photos | `heroImages` |
| Coordinators | `coordinators` |
| Map location | `mapQuery` |

### Editing directly on GitHub
1. Click `index.html` → click the ✏️ pencil icon.
2. Make your change in the EDIT section.
3. Click **Commit changes**.

If the site is connected to Vercel, it updates automatically within a minute.

### Photos
School photos are in the `images/` folder. To replace one, upload a new photo with the **same file name**.
