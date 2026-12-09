<script setup lang="ts">
import SharedSidebar from '@/components/app/SharedSidebar.vue'
</script>

<template>
  <SharedSidebar />
  <main class="pt-14 pl-64">
    <section class="mx-auto flex max-w-3xl flex-col gap-4 px-8 py-10">
      <div>
        <nav aria-label="Breadcrumb">
          <ol class="flex items-center gap-1.5 text-sm text-neutral-500">
            <li>Actions</li>
            <li aria-hidden="true">&gt;</li>
            <li class="font-medium text-neutral-900">Button</li>
          </ol>
        </nav>
      </div>
      <div class="flex flex-col gap-2">
        <h1 class="text-3xl font-semibold tracking-tight text-neutral-900">Button</h1>
        <p class="text-base text-neutral-500">
          Displays a button or a component that looks like a button.
        </p>
      </div>
    </section>
  </main>
</template>
