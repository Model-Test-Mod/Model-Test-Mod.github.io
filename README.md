---
title: Model Test
description: A mod which adds more tracks to the Create Mod.
image: /assets/images/icon.png
permalink: /
---

<style>
  #download-progress {
    height: 20px;
    background: #ddd;
    border-radius: 10px;
    overflow: hidden;
  }

  #download-progress-fill {
    height: 100%;
    background: #2ea043;
    transition: width 0.5s;
  }
</style>

<div>
  <strong>100 Downloads Milestone:</strong>
  <div id="download-progress">
    <div id="download-progress-fill"></div>
  </div>
  <div id="download-progress-text"></div>
</div>

<script>
fetch("https://api.cfwidget.com/1892417")
  .then(res => res.json())
  .then(data => {
    const downloads = data.downloads.total;
    const progress = Math.min(downloads, 100);

    document.getElementById("download-progress-fill").style.width = progress + "%";
    document.getElementById("download-progress-text").textContent =
      downloads + " / 100 downloads (" + progress + "%)";
  });
</script>

<br>

<style>
  #download-progress {
    height: 20px;
    background: #ddd;
    border-radius: 10px;
    overflow: hidden;
  }

  #download-progress-fill {
    height: 100%;
    background: #2ea043;
    transition: width 0.5s;
  }
</style>

<div>
  <strong>500 Downloads Milestone:</strong>
  <div id="download-progress-500">
    <div id="download-progress-fill-500"></div>
  </div>
  <div id="download-progress-text-500"></div>
</div>

<script>
fetch("https://api.cfwidget.com/1892417")
  .then(res => res.json())
  .then(data => {
    const downloads = data.downloads.total;
    const progress = Math.min(downloads, 500);

    document.getElementById("download-progress-fill-500").style.width = progress + "%";
    document.getElementById("download-progress-text-500").textContent =
      downloads + " / 500 downloads (" + progress + "%)";
  });
</script>

<br>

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
