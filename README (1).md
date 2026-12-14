# Skillshelf

**Live site: https://dadoypodador-crypto.github.io/skillshelf1/**

A static website for browsing more than 37,000 open-source GitHub repositories.

- Search and filter by category: Claude skills and agents, MCP servers, coding, awesome lists, learning, images, video and audio, design, dashboards and website starters.
- Filter by AI type: coding, images, video, audio and voice, LLMs and agents, machine learning.
- Rank by GitHub stars (most first or fewest first), or sort by name.
- Download any repository as a ZIP, copy its `git clone` command, and save favorites.
- A "Best AI" page with staff picks and the most starred AI repos for each use case.
- A "My dashboard" page that counts your downloads by day, category and AI type.

Favorites and download counts are stored in the visitor's own browser (localStorage). There is no server and no account.

## Publish it on GitHub Pages

1. Create a new public repository on GitHub named `skillshelf1`.
2. Upload `index.html`, `repos.json` and `.nojekyll` to the root of the repository.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. After a minute your site is live at https://dadoypodador-crypto.github.io/skillshelf1/

To test it on your own computer first, run `python3 -m http.server` in this folder and open http://localhost:8000. Opening `index.html` by double-clicking will not load `repos.json` in most browsers.

## About the data

`repos.json` is one array. Each row is:

`[categoryIndex, "owner/repo", "description", stars, aiTagIndex, "language"]`

- Category indexes: 0 Claude skills & agents, 1 MCP servers, 2 Coding, 3 Awesome lists, 4 Learning, 5 Images, 6 Video & audio, 7 Design & UI, 8 Dashboards & data, 9 Live websites.
- AI tag indexes: -1 none, 0 Coding, 1 Images, 2 Video, 3 Audio & voice, 4 LLMs & agents, 5 Machine learning.
- `stars` is 0 when the count is unknown. About 3,400 repositories have counts, taken from a public ranking of the top projects per language ([EvanLi/Github-Ranking](https://github.com/EvanLi/Github-Ranking)). They are a snapshot and may be out of date.
- Repositories and descriptions were collected from community "awesome" lists, so some may have been renamed, archived or removed. AI tags are assigned from keywords and can be wrong.

To add a repository, add a row to `repos.json`. To change the hand-picked shelf or the Best AI picks, edit the `FEATURED` and `BEST` lists in `index.html`.

## Credits and licenses

Every listed project belongs to its own authors and has its own license. Check a project's license and README before you use it. Add a license for this website's own code that suits you.
