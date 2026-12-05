<template>
    <article :class="['project-card', { 'is-reversed': reversed }]">
        <a class="project-media" :href="project.imageLink" target="_blank" rel="noopener noreferrer">
            <img :src="project.imageSrc" :alt="project.name" loading="lazy">
        </a>

        <div class="project-body">
            <p class="project-date">{{ project.date }}</p>
            <h2 class="project-title">{{ project.name }}</h2>

            <div class="tags">
                <span v-for="(tag, index) in project.tags" :key="index" :class="['tag', 'is-light', tag.class]">{{ tag.name }}</span>
            </div>

            <p class="project-description">{{ project.description }}</p>

            <div class="project-links">
                <a v-for="(link, index) in project.links" :key="index" class="project-link" :href="link.url" target="_blank" rel="noopener noreferrer">
                    <span>{{ link.text }}</span>
                    <fa :icon="['fas', 'chevron-right']" class="fa-xs" />
                </a>
            </div>
        </div>
    </article>
</template>

<script setup>
defineProps({
    project: { type: Object, required: true },
    reversed: { type: Boolean, default: false }
});
</script>

<style>
.project-card {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1.5rem;
    padding: 1.5rem;
    border: 1px solid #e3e9f1;
    border-radius: 14px;
    background: #fff;
    box-shadow: 0 1px 2px rgba(31, 48, 72, 0.04), 0 8px 24px rgba(31, 48, 72, 0.06);
    transition: box-shadow 250ms ease-out, transform 250ms ease-out;
}

.project-card:hover {
    box-shadow: 0 2px 4px rgba(31, 48, 72, 0.06), 0 16px 40px rgba(31, 48, 72, 0.12);
    transform: translateY(-3px);
}

@media screen and (min-width: 900px) {
    .project-card {
        grid-template-columns: 7fr 5fr;
        gap: 2.5rem;
        padding: 2rem;
        align-items: center;
    }

    .project-card .project-media {
        order: 2;
    }

    .project-card.is-reversed {
        grid-template-columns: 5fr 7fr;
    }

    .project-card.is-reversed .project-media {
        order: 0;
    }
}

.project-media {
    display: block;
    overflow: hidden;
    border-radius: 10px;
    background: #eef3f9;
}

.project-media img {
    display: block;
    width: 100%;
    transition: transform 400ms ease-out;
}

.project-media:hover img,
.project-media:focus-visible img {
    transform: scale(1.03);
}

.project-date {
    margin-bottom: 0.25rem;
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #7091b9;
}

.project-title {
    margin-bottom: 0.9rem;
    font-size: 1.75rem;
    font-weight: 700;
    line-height: 1.2;
    letter-spacing: -0.01em;
    color: #1f3048;
}

.project-card .tags {
    margin-bottom: 0.5rem;
}

.project-card .tags .tag {
    font-weight: 600;
}

.project-description {
    margin-bottom: 1.5rem;
    line-height: 1.7;
    color: #4a5568;
}

.project-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.6rem;
}

.project-link {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.55rem 1.1rem;
    border-radius: 8px;
    background: #283c54;
    font-weight: 600;
    font-size: 0.95rem;
    color: #fff;
    transition: background-color 200ms ease-out;
}

.project-link:hover,
.project-link:focus-visible {
    background: #4a6a93;
    color: #fff;
}

.project-link svg {
    transition: transform 200ms ease-out;
}

.project-link:hover svg {
    transform: translateX(3px);
}

@media (prefers-reduced-motion: reduce) {
    .project-card,
    .project-media img,
    .project-link svg {
        transition: none;
    }

    .project-card:hover,
    .project-media:hover img,
    .project-link:hover svg {
        transform: none;
    }
}
</style>
