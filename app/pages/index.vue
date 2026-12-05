<template>
    <div>
        <header class="hero site-header">
            <div class="hero-body">
                <div class="container">
                    <p class="eyebrow">Tech Lead Engineer</p>

                    <h1 class="title is-1 site-name">
                        <span class="name-accent">Jordan</span> Smith
                    </h1>

                    <!-- About -->
                    <p class="intro">
                        I'm a tech lead engineer based in the Atlanta area, focused on building software that's dependable, maintainable, and
                        a pleasure to use. These days I work mainly in .NET and React, and I enjoy helping teams turn good ideas into
                        well-crafted products. Feel free to connect with me below.
                    </p>
                    <!-- /About -->

                    <ul class="chips" aria-label="Highlights">
                        <li class="chip">
                            <fa :icon="['fas', 'location-dot']" />
                            Atlanta area
                        </li>
                        <li class="chip">.NET</li>
                        <li class="chip">React</li>
                    </ul>

                    <!-- Social -->
                    <nav class="social-links" aria-label="Social links">
                        <a class="social-link" href="https://github.com/jordan-r-smith" target="_blank" rel="noopener noreferrer">
                            <fa :icon="['fab', 'github']" />
                            <span>GitHub</span>
                        </a>
                        <a class="social-link" href="https://www.linkedin.com/in/jordanrsmith" target="_blank" rel="noopener noreferrer">
                            <fa :icon="['fab', 'linkedin']" />
                            <span>LinkedIn</span>
                        </a>
                    </nav>
                    <!-- /Social -->
                </div>
            </div>
        </header>

        <main class="projects">
            <div class="container">
                <ProjectShowcase
                    v-for="(project, index) in projects"
                    :key="index"
                    :project="project"
                    :reversed="index % 2 === 1"
                />
            </div>
        </main>
    </div>
</template>

<script setup>
import projects from "~/data/projects.json";
</script>

<style>
.site-header {
    position: relative;
    overflow: hidden;
    color: #fff;
    background:
        radial-gradient(circle at 85% 15%, rgba(255, 255, 255, 0.18), transparent 40%),
        radial-gradient(circle at 10% 90%, rgba(112, 145, 185, 0.55), transparent 45%),
        linear-gradient(135deg, #1f3048 0%, #283c54 45%, #4a6a93 100%);
}

/* Subtle dot grid texture */
.site-header::before {
    content: "";
    position: absolute;
    inset: 0;
    background-image: radial-gradient(rgba(255, 255, 255, 0.12) 1px, transparent 1px);
    background-size: 22px 22px;
    mask-image: linear-gradient(to bottom, #000, transparent 85%);
    pointer-events: none;
}

.site-header .hero-body {
    position: relative;
    padding: 5rem 1.5rem 4.5rem;
}

.eyebrow {
    display: inline-block;
    margin-bottom: 1rem;
    padding-left: 0.75rem;
    border-left: 3px solid #9fbce0;
    font-size: 0.85rem;
    font-weight: 600;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: #c9daef;
}

.site-name.title.is-1 {
    color: #fff;
    font-size: clamp(2.75rem, 7vw, 4.5rem);
    font-weight: 700;
    letter-spacing: -0.02em;
    line-height: 1.05;
    margin-bottom: 1.5rem;
}

.name-accent {
    background: linear-gradient(90deg, #9fbce0, #d8e6f6);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
}

.intro {
    max-width: 44rem;
    font-size: 1.2rem;
    line-height: 1.7;
    color: rgba(255, 255, 255, 0.85);
}

.chips {
    display: flex;
    flex-wrap: wrap;
    gap: 0.6rem;
    margin: 1.75rem 0 2rem;
    list-style: none;
}

.chip {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
    padding: 0.35rem 0.9rem;
    border: 1px solid rgba(255, 255, 255, 0.25);
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.08);
    font-size: 0.9rem;
    font-weight: 500;
    color: #fff;
}

.social-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
}

.social-link {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    padding: 0.7rem 1.3rem;
    border: 1px solid rgba(255, 255, 255, 0.6);
    border-radius: 8px;
    font-weight: 600;
    color: #fff;
    transition: background-color 200ms ease-out, color 200ms ease-out, transform 200ms ease-out;
}

.social-link svg {
    font-size: 1.3rem;
}

.social-link:hover,
.social-link:focus-visible {
    background: #fff;
    color: #283c54;
    transform: translateY(-2px);
}

.projects {
    padding: 3.5rem 1.5rem 5rem;
    background: #f4f7fb;
}

.projects .container {
    display: flex;
    flex-direction: column;
    gap: 2rem;
}

@media (prefers-reduced-motion: reduce) {
    .social-link {
        transition: none;
    }
    .social-link:hover,
    .social-link:focus-visible {
        transform: none;
    }
}
</style>
