<template>
  <div class="app-shell">
    <NuxtPwaManifest />
    <!-- First tab stop: skips the header navigation (WCAG 2.4.1) -->
    <a href="#main" class="skip-link">Zum Inhalt springen</a>
    <AppHeader />
    <!-- tabindex -1 so the skip link moves the keyboard focus, not only the scroll position -->
    <main id="main" class="app-main" tabindex="-1">
      <NuxtPage />
    </main>
    <AppFooter />
  </div>
</template>



<style>
/* Global base styles, built only from semantic tokens */
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font: var(--text-body);
  color: var(--color-text-primary);
  background: var(--color-bg);
}

a {
  color: var(--color-text-link);
}

:focus-visible {
  outline: 3px solid var(--color-focus-ring);
  outline-offset: 2px;
}

/* Keeps focused elements out from under the sticky header when tabbing (WCAG 2.4.11) */
html {
  scroll-padding-top: 6rem;
}

/* The main element is only a skip-link target, a focus ring around the whole page is noise */
.app-main:focus {
  outline: none;
}

.skip-link {
  position: absolute;
  top: var(--space-2);
  left: var(--space-2);
  z-index: 20; /* above the sticky header */
  padding: var(--space-2) var(--space-4);
  font: var(--text-button);
  color: var(--color-on-accent);
  background: var(--color-accent);
  border-radius: var(--radius-sm);
  transform: translateY(-200%);
}

.skip-link:focus {
  transform: none;
}

/* Text only for screen readers, shared by all components */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.app-shell {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-main {
  flex: 1;
  width: 100%;
  max-width: 72rem;
  margin: 0 auto;
  padding: var(--space-section) var(--space-page-gutter);
}
</style>