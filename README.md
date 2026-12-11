# kellyncarlson.com

Personal website of Kellyn Carlson, built with Jekyll and hosted free on GitHub Pages.
GitHub rebuilds the site automatically about a minute after any change is saved.

## Write a blog post

**Easiest way:** go to **www.kellyncarlson.com/write/**, fill in the title and topics, and click **Open in GitHub**. (Bookmark that page. It isn't linked anywhere on the site.)

**Or do it by hand:**

1. Open the `_posts` folder in this repository and click **Add file > Create new file**.
2. Name the file with the date and a short title: `2026-12-15-my-post-title.md`
3. Paste this at the top, then write your post underneath:

   ```
   ---
   title: "My post title"
   tags: [coaching, classroom]
   ---

   Your post starts here.
   ```

4. Click **Commit changes** (twice). The post is live in about a minute.

A starter file is in `templates/new-post.md`.

### Adding photos
- Upload photos to `assets/images/posts/` (**Add file > Upload files**).
- Put a photo inside a post: `![Team photo after the final](/assets/images/posts/team-final.jpg)`
- Use a photo as the post's cover and its preview when shared: add `image: /assets/images/posts/team-final.jpg` to the top section of the post.

### Editing or deleting a post
Open the file in `_posts`, click the pencil icon to edit or the **...** menu to delete, then commit.

## Editing pages

| Page | File |
|---|---|
| Home | `index.html` |
| About | `about.md` |
| Education | `education.md` |
| Student work | `student-work.md` |
| Resume | `resume.md` |
| Athletics | `athletics.md` |
| Top menu | `_data/navigation.yml` |
| Colors and fonts | `assets/css/style.css` |

## Optional files that appear automatically
- **Headshot on the home page:** upload a photo named exactly `headshot.jpg` to `assets/images/`.
- **Download button on the resume page:** upload your resume as `resume.pdf` to `assets/files/`.

## Where things live
- Domain: registered at Squarespace (DNS points to GitHub Pages)
- Hosting: GitHub Pages, from the `main` branch of this repository

