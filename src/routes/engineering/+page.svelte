<script lang="ts">
  import { engineeringExperience } from "$lib/data/engineering";
  import { reveal } from "$lib/actions/reveal";
  import { onMount } from "svelte";

  // Add files to src/lib/assets/engineering and update these paths as work is ready to show.
  const projects = [
    {
      number: "01",
      title: "Movement, made visible",
      category: "Computer vision · 3D reconstruction",
      description:
        "Tools for capturing, reconstructing, and understanding human movement across space.",
      media: "movement-demo.mp4",
      type: "video",
    },
    {
      number: "02",
      title: "Bodies of data",
      category: "Interactive systems · Visualization",
      description:
        "Experiments that turn data into something embodied, spatial, and felt.",
      media: "data-physicalization.jpg",
      type: "image",
    },
    {
      number: "03",
      title: "Seeing systems differently",
      category: "Machine learning · Creative tools",
      description:
        "A collection of prototypes exploring how intelligent systems can support creative practice.",
      media: "creative-tools.mp4",
      type: "video",
    },
  ];

  let activeSection = $state("");

  onMount(() => {
    const observer = new IntersectionObserver(
      (entries) => {
        for (const entry of entries)
          if (entry.isIntersecting) activeSection = entry.target.id;
      },
      { threshold: 0.2, rootMargin: "-10% 0px -70% 0px" }
    );
    document
      .querySelectorAll(".cv-section")
      .forEach((section) => observer.observe(section));
    return () => observer.disconnect();
  });
</script>

<svelte:head>
  <title>Engineering</title>
  <meta
    name="description"
    content="Embodied and Tangible data with a backing in industry experience. "
  />
</svelte:head>

<section class="portfolio">
  <div class="intro reveal" use:reveal>
    <h1>Making technology<br />feel <em>human.</em></h1>
  </div>

  <div class="work-heading reveal" use:reveal>
    <span>Selected work</span>
  </div>

  <div class="project-grid">
    {#each projects as project, i}
      <article class:wide={i === 0} class="project reveal" use:reveal>
        <div class="media-frame" class:video-frame={project.type === "video"}>
          {#if project.type === "video"}
            <video
              src={`/src/lib/assets/engineering/${project.media}`}
              muted
              loop
              autoplay
              playsinline
              aria-label={project.title}
            ></video>
          {:else}
            <img
              src={`/src/lib/assets/engineering/${project.media}`}
              alt={project.title}
            />
          {/if}
          <div class="media-placeholder">
            <span class="placeholder-icon">
              {project.type === "video" ? "▶" : "＋"}
            </span>
            <span>
              {project.type === "video" ? "VIDEO STUDY" : "IMAGE / PROCESS"}
            </span>
            <small>
              Drop <code>{project.media}</code> into
              <code>src/lib/assets/engineering/</code>
            </small>
          </div>
          <span class="media-index">{project.number} / 03</span>
        </div>
        <div class="project-info">
          <div>
            <p class="category">{project.category}</p>
            <h2>{project.title}</h2>
            <p class="description">{project.description}</p>
          </div>
        </div>
      </article>
    {/each}
  </div>

  <div class="note reveal" use:reveal>
    <span class="note-mark">✳</span>
    <p>
      I am interested in the overlap between movement and interactive
      visualization, including physical gesture and dance as a way to encounter
      and experience complex data.
    </p>
  </div>

  <header class="nav-header">
    <div class="section-label">Background</div>
    <nav class="section-nav">
      <a href="#education" class:active={activeSection === "education"}>
        Education
      </a>
      <a href="#research" class:active={activeSection === "research"}>Lab</a>
      <a href="#industry" class:active={activeSection === "industry"}>
        Industry
      </a>
    </nav>
  </header>

  {#each engineeringExperience as section}
    <section class="cv-section" id={section.id}>
      <h2 class="section-title reveal" use:reveal>{section.section}</h2>
      {#each section.entries as entry}
        <div class="entry reveal" use:reveal>
          <div class="meta"><span class="year-badge">{entry.years}</span></div>
          <div class="content">
            <h3>{entry.title}</h3>
            <p class="organization">{entry.organization}</p>
            {#if entry.description}<ul class="styled-list">
                {#each entry.description as item}<li>{item}</li>{/each}
              </ul>{/if}
            {#if entry.relevant_coursework}<div class="coursework-section">
                <h4>Relevant Coursework</h4>
                <div class="tag-container">
                  {#each entry.relevant_coursework as item}<span
                      class="course-tag"
                    >
                      {item}
                    </span>{/each}
                </div>
              </div>{/if}
            {#if entry.projects}<div class="projects">
                <h4>Selected Projects</h4>
                <div class="project-links">
                  {#each entry.projects as project}<a
                      href={project.link}
                      target="_blank"
                      rel="noopener noreferrer"
                      class="project-card"
                    >
                      <span class="project-title-link">{project.name}</span>
                      <p>{project.description}</p>
                    </a>{/each}
                </div>
              </div>{/if}
          </div>
        </div>
      {/each}
    </section>
  {/each}
</section>

<style>
  :global(html) {
    scroll-behavior: smooth;
  }
  .portfolio {
    max-width: 1440px;
    margin: 0 auto;
  }
  .eyebrow,
  .category,
  .work-heading,
  .section-label,
  .section-title,
  .media-index {
    font-size: 0.68rem;
    text-transform: uppercase;
    letter-spacing: 0.13em;
  }
  .eyebrow {
    display: flex;
    align-items: center;
    gap: 0.65rem;
    margin: 2rem 0 2.5rem;
    color: #63665b;
  }
  .status-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #b6c34b;
    box-shadow: 0 0 0 4px #b6c34b25;
  }
  .intro {
    display: grid;
    grid-template-columns: 1.35fr 0.65fr;
    gap: 8%;
    align-items: end;
    padding: 0 0 5rem;
  }
  h1 {
    font-family: "Texturina", serif;
    font-size: clamp(3.8rem, 9vw, 8.5rem);
    font-weight: 300;
    letter-spacing: -0.065em;
    line-height: 0.91;
    margin: 0;
  }
  h1 em {
    color: #888f51;
    font-weight: 300;
  }
  .intro > p {
    max-width: 390px;
    font-size: 0.94rem;
    line-height: 1.9;
    color: #4d4b45;
    margin: 0 0 0.5rem;
  }
  .work-heading {
    display: flex;
    justify-content: space-between;
    border-top: 1px solid #17171430;
    padding: 1rem 0 1.5rem;
    color: #69675f;
  }
  .project-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem 1.5rem;
  }
  .project.wide {
    grid-column: 1 / -1;
  }
  .media-frame {
    position: relative;
    overflow: hidden;
    aspect-ratio: 4 / 3;
    background: #dfded5;
  }
  .wide .media-frame {
    aspect-ratio: 2.05 / 1;
    background: #d5d9c7;
  }
  .media-frame img,
  .media-frame video {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    position: relative;
    z-index: 1;
    transition: transform 0.7s cubic-bezier(0.2, 0.7, 0.2, 1);
  }
  .media-frame:hover img,
  .media-frame:hover video {
    transform: scale(1.025);
  }
  .media-placeholder {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.65rem;
    color: #62634f;
    font-size: 0.64rem;
    letter-spacing: 0.12em;
  }
  .placeholder-icon {
    width: 42px;
    height: 42px;
    border: 1px solid #777b5d80;
    display: grid;
    place-items: center;
    border-radius: 50%;
    font-size: 0.85rem;
  }
  .media-placeholder small {
    margin-top: 0.4rem;
    text-transform: none;
    letter-spacing: 0;
    font-size: 0.7rem;
    opacity: 0.75;
  }
  .media-placeholder code {
    font: inherit;
  }
  .media-frame:has(img[src]),
  .media-frame:has(video[src]) {
    background: #dfded5;
  }
  .media-frame:has(img:not([src])),
  .media-frame:has(video:not([src])) {
    background: #dfded5;
  }
  .media-index {
    position: absolute;
    z-index: 2;
    left: 1rem;
    bottom: 1rem;
    color: #fff;
    text-shadow: 0 1px 6px #0008;
    font-size: 0.6rem;
  }
  .project-info {
    padding: 1.15rem 0 0;
    display: flex;
    justify-content: space-between;
    gap: 1rem;
  }
  .category {
    color: #77786b;
    margin: 0 0 0.5rem;
    font-size: 0.59rem;
  }
  .project-info h2 {
    font-family: "Texturina", serif;
    font-size: clamp(1.5rem, 2.5vw, 2.2rem);
    font-weight: 400;
    margin: 0;
    letter-spacing: -0.03em;
  }
  .description {
    max-width: 600px;
    color: #65635d;
    line-height: 1.7;
    font-size: 0.82rem;
    margin: 0.5rem 0 0;
  }
  .project-arrow {
    font-size: 1.3rem;
    padding-top: 0.3rem;
  }
  .note {
    margin: 7rem 0;
    padding: 2.5rem 0;
    border-top: 1px solid #17171430;
    border-bottom: 1px solid #17171430;
    display: grid;
    grid-template-columns: 48px 1fr auto;
    gap: 1.3rem;
    align-items: center;
  }
  .note-mark {
    font-size: 1.6rem;
    color: #888f51;
  }
  .note p {
    font-family: "Texturina", serif;
    font-size: clamp(1.2rem, 2.1vw, 1.9rem);
    max-width: 700px;
    line-height: 1.35;
    margin: 0;
  }
  .note a {
    color: #66645c;
    font-size: 0.7rem;
    line-height: 1.8;
    text-decoration: none;
    white-space: nowrap;
  }
  .note a span {
    display: block;
    color: #111;
  }
  .nav-header {
    display: flex;
    align-items: end;
    justify-content: space-between;
    border-bottom: 1px solid #17171430;
    padding-bottom: 0.8rem;
    margin-bottom: 2rem;
  }
  .section-label {
    color: #77766e;
  }
  .section-nav {
    display: flex;
    gap: 1.8rem;
  }
  .section-nav a {
    color: #68665e;
    font-size: 0.68rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    text-decoration: none;
  }
  .section-nav a.active,
  .section-nav a:hover {
    color: #111;
  }
  .section-title {
    font-weight: 500;
    color: #74736b;
    margin: 3rem 0 0;
  }
  .entry {
    display: grid;
    grid-template-columns: 180px 1fr;
    gap: 3.5rem;
    padding: 2.5rem 0;
    border-top: 1px solid #17171418;
  }
  .year-badge {
    font-size: 0.72rem;
    color: #67655e;
  }
  .content h3 {
    font-family: "Texturina", serif;
    font-size: 1.8rem;
    font-weight: 400;
    margin: 0;
  }
  .organization {
    margin: 0.45rem 0 1.3rem;
    font-size: 0.85rem;
    color: #77756e;
  }
  .research-link,
  .project-title-link {
    color: #111;
    text-decoration: none;
    font-size: 0.8rem;
  }
  .styled-list {
    padding-left: 1.1rem;
    max-width: 850px;
    margin: 0 0 1.5rem;
  }
  .styled-list li {
    margin: 0 0 0.65rem;
    line-height: 1.7;
    font-size: 0.84rem;
    color: #4d4b45;
  }
  .coursework-section,
  .projects {
    margin-top: 1.8rem;
  }
  .coursework-section h4,
  .projects h4 {
    font-size: 0.64rem;
    text-transform: uppercase;
    letter-spacing: 0.12em;
    color: #77756e;
    font-weight: 400;
  }
  .tag-container {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
  }
  .course-tag {
    border: 1px solid #17171420;
    padding: 0.4rem 0.65rem;
    font-size: 0.68rem;
    color: #55534d;
  }
  .project-links {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }
  .project-card {
    color: inherit;
    text-decoration: none;
    border-top: 1px solid #17171420;
    padding: 1rem 0;
  }
  .project-card p {
    color: #66645e;
    font-size: 0.78rem;
    line-height: 1.6;
  }
  @media (max-width: 760px) {
    .intro {
      grid-template-columns: 1fr;
      gap: 2rem;
      padding-bottom: 3.5rem;
    }
    .intro > p {
      max-width: 520px;
    }
    .project-grid {
      grid-template-columns: 1fr;
      gap: 2.8rem;
    }
    .project.wide {
      grid-column: auto;
    }
    .wide .media-frame,
    .media-frame {
      aspect-ratio: 4 / 3;
    }
    .note {
      grid-template-columns: 30px 1fr;
      margin: 4rem 0;
    }
    .note a {
      grid-column: 2;
    }
    .entry {
      grid-template-columns: 1fr;
      gap: 0.8rem;
      padding: 1.7rem 0;
    }
    .nav-header {
      align-items: flex-start;
      flex-direction: column;
      gap: 1rem;
    }
    .section-nav {
      gap: 1.1rem;
    }
  }
  @media (max-width: 480px) {
    .project-links {
      grid-template-columns: 1fr;
    }
    .work-heading {
      font-size: 0.58rem;
    }
  }
</style>
