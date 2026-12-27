---
title: Model Test
description: A mod which adds more tracks to the Create Mod.
image: /assets/images/icon.png
permalink: /
---

<label><input type="checkbox" id="beta" autocomplete="off"> Show beta versions</label>

<div id="releases"></div>

<script>
fetch("https://api.github.com/repos/Model-Test-Mod/Model-Test/releases?per_page=100", {
  headers: { Accept: "application/vnd.github.html+json" }
})
  .then(res => res.json())
  .then(releases => {
    releases.sort((a, b) => b.published_at.localeCompare(a.published_at));
    const beta = document.getElementById("beta");
    const show = () => {
      document.getElementById("releases").innerHTML = releases
        .filter(r => beta.checked || !r.prerelease)
        .map(r => "<h2>" + (r.prerelease ? "Beta " : "Release ") + (r.name || r.tag_name) + "</h2>" + (r.body_html || ""))
        .join("");
    };
    beta.onchange = show;
    show();
  });
</script>