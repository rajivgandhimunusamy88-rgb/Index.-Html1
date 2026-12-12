
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>InternHub - Internship Board</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f4f7fc;
  color: #172554;
}

header {
  background: #173b83;
  color: white;
  padding: 22px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
}

header h2 {
  font-size: 25px;
}

header span {
  color: #a8d4ff;
}

.hero {
  text-align: center;
  padding: 55px 15px 35px;
}

.hero h1 {
  font-size: 34px;
  margin-bottom: 12px;
}

.hero p {
  color: #64748b;
  font-size: 16px;
}

.search-area {
  max-width: 750px;
  margin: 25px auto;
  padding: 0 15px;
  display: flex;
  gap: 10px;
}

input, select {
  padding: 14px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 15px;
  background: white;
  min-width: 0;
}

input {
  flex: 1;
}

select {
  width: 180px;
}

.container {
  padding: 20px 7% 50px;
}

.container h2 {
  margin-bottom: 22px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}

.card {
  background: white;
  padding: 24px;
  border-radius: 13px;
  box-shadow: 0 3px 15px #0000000d;
  border: 1px solid #e2e8f0;
}

.tag {
  display: inline-block;
  background: #e0edff;
  color: #174ea6;
  padding: 6px 11px;
  border-radius: 20px;
  font-size: 12px;
  margin-bottom: 15px;
}

.card h3 {
  margin-bottom: 9px;
  font-size: 20px;
}

.company {
  color: #64748b;
  margin-bottom: 15px;
}

.info {
  margin: 10px 0;
  color: #475569;
  font-size: 14px;
}

button {
  border: none;
  background: #2563eb;
  color: white;
  padding: 12px 18px;
  border-radius: 7px;
  cursor: pointer;
  font-size: 14px;
  margin-top: 15px;
  width: 100%;
}

button:hover {
  background: #173b83;
}

footer {
  text-align: center;
  background: #173b83;
  color: white;
  padding: 22px;
}

#message {
  text-align: center;
  color: #64748b;
  padding: 25px;
}

@media(max-width: 600px) {
  header {
    justify-content: center;
    text-align: center;
  }

  .hero h1 {
    font-size: 27px;
  }

  .search-area {
    flex-direction: column;
  }

  select {
    width: 100%;
  }

  .container {
    padding: 20px 5% 40px;
  }
}
</style>
</head>

<body>

<header>
  <h2>Intern<span>Hub</span></h2>
  <p>Find Your Future Career</p>
</header>

<section class="hero">
  <h1>Find Your Dream Internship</h1>
  <p>Explore opportunities. Learn new skills. Build your future.</p>
</section>

<div class="search-area">
  <input type="text" id="search"
    placeholder="Search internships..."
    oninput="filterJobs()">

  <select id="category" onchange="filterJobs()">
    <option value="all">All Categories</option>
    <option value="AI & ML">AI & ML</option>
    <option value="Web Development">Web Development</option>
    <option value="Data Science">Data Science</option>
    <option value="Python">Python</option>
  </select>
</div>

<section class="container">
  <h2>Latest Internship Opportunities</h2>
  <div class="cards" id="jobList"></div>
  <p id="message"></p>
</section>

<footer>
  <p>© 2026 InternHub | Internship Board</p>
  <p>Learn Today. Lead Tomorrow.</p>
</footer>

<script>
const jobs = [
  {
    title: "AI & ML Intern",
    company: "Tech Solutions",
    category: "AI & ML",
    location: "Remote",
    duration: "2 Months",
    type: "Free Internship"
  },
  {
    title: "Web Developer Intern",
    company: "Digital Innovations",
    category: "Web Development",
    location: "Chennai",
    duration: "3 Months",
    type: "Free Internship"
  },
  {
    title: "Data Science Intern",
    company: "Future Analytics",
    category: "Data Science",
    location: "Remote",
    duration: "2 Months",
    type: "Free Internship"
  },
  {
    title: "Python Developer Intern",
    company: "Code World",
    category: "Python",
    location: "Bangalore",
    duration: "3 Months",
    type: "Free Internship"
  },
  {
    title: "Machine Learning Intern",
    company: "AI Labs",
    category: "AI & ML",
    location: "Remote",
    duration: "1 Month",
    type: "Free Internship"
  },
  {
    title: "Frontend Developer Intern",
    company: "Creative Web",
    category: "Web Development",
    location: "Salem",
    duration: "2 Months",
    type: "Free Internship"
  }
];

function displayJobs(list) {
  const jobList = document.getElementById("jobList");
  const message = document.getElementById("message");

  jobList.innerHTML = "";

  if (list.length === 0) {
    message.textContent = "No internships found. Try another search.";
    return;
  }

  message.textContent = "";

  list.forEach(job => {
    jobList.innerHTML += `
      <div class="card">
        <span class="tag">${job.category}</span>
        <h3>${job.title}</h3>
        <p class="company">${job.company}</p>
        <p class="info">📍 ${job.location}</p>
        <p class="info">⏳ ${job.duration}</p>
        <p class="info">💼 ${job.type}</p>
        <button onclick="applyJob('${job.title}')">
          Apply Now
        </button>
      </div>
    `;
  });
}

function filterJobs() {
  const search = document.getElementById("search")
    .value.toLowerCase();

  const category = document.getElementById("category")
    .value;

  const filtered = jobs.filter(job => {
    const matchesSearch =
      job.title.toLowerCase().includes(search) ||
      job.company.toLowerCase().includes(search) ||
      job.category.toLowerCase().includes(search);

    const matchesCategory =
      category === "all" || job.category === category;

    return matchesSearch && matchesCategory;
  });

  displayJobs(filtered);
}

function applyJob(title) {
  alert("You selected: " + title +
    "\nThis is a demo internship listing.");
}

displayJobs(jobs);
</script>

</body>
</html>
