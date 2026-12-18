<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>John - Junior Frontend Developer</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background-color: #f5f5f5;
      color: #111;
      line-height: 1.5;
      padding: 20px;
    }

    .resume {
      max-width: 800px;
      margin: 0 auto;
      background-color: #fff;
      border: 2px solid #111;
      padding: 60px 80px;
      min-height: 1000px;
    }

    .top-line {
      border-top: 2px solid #111;
      width: 75%;
      margin-bottom: 25px;
    }

    h1 {
      font-size: 32px;
      font-weight: 600;
      margin-bottom: 8px;
    }

    .role {
      color: #2e8b57;
      font-size: 16px;
      margin-bottom: 16px;
    }

    .contact {
      font-size: 15px;
      margin-bottom: 24px;
    }

    .contact p {
      margin-bottom: 2px;
    }

    .section {
      margin-bottom: 24px;
    }

    .section-title {
      color: #2e8b57;
      font-size: 16px;
      font-weight: normal;
      margin-bottom: 10px;
    }

    .skills-text {
      font-size: 15px;
    }

    .item {
      margin-bottom: 20px;
    }

    .item-title {
      color: #1e6bd6;
      font-size: 16px;
      font-weight: normal;
      margin-bottom: 4px;
    }

    .item-date {
      font-size: 15px;
      margin-bottom: 6px;
    }

    ul {
      margin-left: 20px;
      margin-bottom: 8px;
      font-size: 15px;
    }

    li {
      margin-bottom: 4px;
    }

    .item-skills {
      font-size: 15px;
    }

    a {
      color: #111;
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    @media print {
      body {
        background: #fff;
        padding: 0;
      }
      .resume {
        border: 2px solid #111;
        max-width: 100%;
        padding: 40px 60px;
      }
    }
  </style>
</head>
<body>

  <div class="resume">
    <div class="top-line"></div>

    <h1>John</h1>
    <p class="role">Junior Frontend Developer</p>

    <div class="contact">
      <p>Berlin, Germany</p>
      <p>+7 (999) 777-11-22</p>
      <p>roma23.Samara@example.com</p>
    </div>

    <div class="section">
      <h2 class="section-title">Skills</h2>
      <p class="skills-text">HTML, Git, GitHub</p>
    </div>

    <div class="section">
      <h2 class="section-title">Projects &amp; Practice</h2>

      <div class="item">
        <h3 class="item-title">Personal Projects, GitHub - Frontend Developer</h3>
        <p class="item-date">2024 to Present</p>
        <ul>
          <li>Building and publishing web pages using semantic HTML.</li>
          <li>Practicing page structure, basic web accessibility, and clean markup.</li>
          <li>Using Git and GitHub for version control and hosting projects.</li>
        </ul>
        <p class="item-skills">Skills: HTML, Git, GitHub</p>
      </div>
    </div>

    <div class="section">
      <h2 class="section-title">Across the Internet</h2>
      <p class="skills-text">
        GitHub: <a href="https://github.com/8sym4nfmfh-pixel" target="_blank">https://roadmap.sh/projects/single-page-cv
      </p>
    </div>
  </div>

</body>
</html>
