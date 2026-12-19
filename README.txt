THE KNOWLEDGE JOURNAL — ALTERNATE DESIGN
Squad 2 · BIT-CT I-A1

This is an alternate visual version of The Knowledge Journal.
It includes 12 members, their individual violet shades, search, favorites,
three question tabs, and an in-page work viewer.

UPLOAD PERMISSIONS
There is deliberately NO public upload form or upload button.
Only the site owner edits index.html and adds work files to the works folder.
Visitors can only view the published work.

ADDING NOTEBOOK IMAGES
1. Add image files inside the works folder.
2. Edit index.html and find: const workFiles=people.map(()=>[null,null,null]);
3. Replace it with an array of 12 rows, each containing 3 file paths.
Example:
const workFiles=[
 ["works/janel-eq1.jpg","works/janel-eq2.jpg","works/janel-eq3.jpg"],
 [null,null,null],
 ...
];
Keep rows in the same order as the member list.
4. Upload the updated index.html and works folder to the repository root.

The exact question wording and notebook images are placeholders until supplied.
GitHub Pages is static hosting; this package does not include a public upload system.
