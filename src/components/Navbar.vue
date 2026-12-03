<template>
  <div v-cloak v-if="links" class="container-fluid">
    <nav
      class="navbar"
      :class="{ 'is-overflowing': isOverflowing }"
      role="navigation"
      aria-label="main navigation"
    >
      <div class="container">
        <div class="navbar-brand">
          <a
            role="button"
            aria-label="menu"
            aria-expanded="false"
            class="navbar-burger"
            :class="{ 'is-active': showMenu }"
            @click="$emit('navbar-toggle')"
          >
            <span aria-hidden="true"></span>
            <span aria-hidden="true"></span>
            <span aria-hidden="true"></span>
          </a>
        </div>
        <div class="navbar-menu" :class="{ 'is-active': showMenu }">
          <div class="navbar-start">
            <a
              v-for="(link, key) in links"
              :key="key"
              class="navbar-item"
              rel="noreferrer"
              :href="link.url"
              :target="link.target"
            >
              <i v-if="link.icon" :class="['fa-fw', link.icon]"></i>
              {{ link.name }}
            </a>
          </div>
          <div class="navbar-end">
            <slot></slot>
          </div>
        </div>
      </div>
    </nav>
  </div>
</template>

<script>
export default {
  name: "Navbar",
  props: {
    open: {
      type: Boolean,
      default: false,
    },
    links: Array,
  },
  emits: ["navbar-toggle", "navbar-close"],
  data() {
    return {
      isOverflowing: false,
      resizeFrame: null,
    };
  },
  computed: {
    showMenu() {
      return this.isOverflowing && this.open;
    },
  },
  watch: {
    isOverflowing() {
      this.$emit("navbar-close");
    },
    links: {
      deep: true,
      handler() {
        this.$nextTick(() => this.checkOverflow());
      },
    },
  },
  mounted() {
    window.addEventListener("resize", this.checkOverflow);
    this.$nextTick(() => this.checkOverflow());
  },
  beforeUnmount() {
    window.removeEventListener("resize", this.checkOverflow);

    if (this.resizeFrame !== null) {
      cancelAnimationFrame(this.resizeFrame);
    }
  },
  methods: {
    checkOverflow() {
      if (this.resizeFrame !== null) return;

      this.resizeFrame = requestAnimationFrame(() => {
        this.resizeFrame = null;

        const navbar = this.$el.querySelector(".navbar");
        const container = navbar?.querySelector(":scope > .container");
        const brand = navbar?.querySelector(".navbar-brand");
        const start = navbar?.querySelector(".navbar-start");
        const end = navbar?.querySelector(".navbar-end");

        if (!container || !brand || !start || !end) return;

        navbar.classList.add("is-measuring");

        const requiredWidth =
          brand.scrollWidth + start.scrollWidth + end.scrollWidth;

        const overflowing = requiredWidth > container.clientWidth + 1;

        navbar.classList.remove("is-measuring");

        if (overflowing !== this.isOverflowing) {
          this.isOverflowing = overflowing;
        }
      });
    },
  },
};
</script>

<style lang="scss" scoped>
@media (min-width: 1023px) {
  i.fa-fw {
    width: 0.8em;
  }
}

.navbar:not(.is-overflowing) {
  display: flex !important;
  align-items: stretch;

  > .container {
    display: flex !important;
  }

  .navbar-burger {
    display: none !important;
  }

  .navbar-menu {
    display: flex !important;
    flex-grow: 1;
    flex-shrink: 0;
    background-color: transparent;
    box-shadow: none;
    padding: 0;
  }

  .navbar-start,
  .navbar-end {
    display: flex !important;
    align-items: stretch;
  }

  .navbar-start {
    justify-content: flex-start;
    margin-right: auto;
  }

  .navbar-end {
    justify-content: flex-end;
    margin-left: auto;
  }

  .navbar-item,
  .navbar-link {
    display: flex !important;
    align-items: center;
  }

  > .container {
    .navbar-brand {
      margin-left: -0.75rem;
    }

    .navbar-menu {
      margin-right: -0.75rem;
    }
  }
}

.navbar.is-overflowing {
  display: block !important;

  > .container {
    display: block !important;

    .navbar-brand {
      margin-left: 0 !important;
    }
  }

  .navbar-burger {
    display: block !important;
  }

  .navbar-menu {
    display: none !important;
    background-color: inherit;
    box-shadow: 0 8px 16px rgba(10, 10, 10, 0.1);
    padding: 0.5rem 0;
    margin-right: 0 !important;
  }

  .navbar-menu.is-active {
    display: block !important;
  }

  .navbar-start {
    display: block !important;
    text-align: left;
  }

  .navbar-end {
    display: flex !important;
    flex-direction: column;
    align-items: flex-end;
    text-align: right;
  }

  .navbar-item,
  .navbar-link {
    display: block !important;
  }

  .navbar-link::after {
    display: none;
  }
}

.navbar.is-measuring {
  > .container {
    display: flex !important;

    .navbar-brand {
      margin-left: 0 !important;
    }
  }

  .navbar-burger {
    display: none !important;
  }

  .navbar-menu,
  &.is-overflowing .navbar-menu,
  &.is-overflowing .navbar-menu.is-active {
    display: flex !important;
    flex: 1 0 auto !important;
    position: static !important;
    visibility: hidden !important;
    background: transparent !important;
    box-shadow: none !important;
    padding: 0 !important;
    margin: 0 !important;
  }

  .navbar-start,
  .navbar-end {
    display: flex !important;
    align-items: stretch;
  }

  .navbar-start {
    justify-content: flex-start;
    margin-right: auto;
  }

  .navbar-end {
    justify-content: flex-end;
    margin-left: auto;
  }

  .navbar-item,
  .navbar-link {
    display: flex !important;
    align-items: center;
  }
}
</style>
