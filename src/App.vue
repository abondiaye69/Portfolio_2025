<script setup>
import { onMounted, onUnmounted, ref } from "vue";
import Swiper from "swiper";
import { EffectCube, Mousewheel, Keyboard } from "swiper/modules";
import "swiper/css";
import "swiper/css/effect-cube";

const hero = {
  name: "N'diaye Abdoulaye",
  role: "Technicien support IT & infra",
  summary:
    "Technicien assistance informatique depuis 2018, passionné par le diagnostic, la résolution de problèmes et l’accompagnement des utilisateurs avec efficacité et pédagogie.",
  phone: "06 07 52 21 78",
  email: "a_ndiaye@outlook.com",
  location: "Lyon, France",
  photo: "https://picsum.photos/450/600?random=9"
};

const aboutDetails = [
  { label: "Expérience", value: "10+ ans" },
  { label: "Pays", value: "France" },
  { label: "Disponibilité", value: "Ouvert aux missions" },
  { label: "Clients satisfaits", value: "40+" },
  { label: "Permis", value: "Permis B + véhicule" },
  { label: "Langues", value: "Français natif" },
  { label: "Stack Web", value: "Vue.js, Symfony" },
  { label: "Rôle", value: "Support & infra" }
];

const skillBars = [
  { name: "Support / Helpdesk", level: 95 },
  { name: "Réseau & Sécu (TCP/IP, VPN)", level: 85 },
  { name: "Systèmes (AD, Windows)", level: 90 },
  { name: "Scripts / SSH", level: 70 },
  { name: "Vue.js / Front", level: 60 }
];

const services = [
  { icon: "fa-pen-ruler", title: "Support & Helpdesk", text: "Diagnostic, résolution incidents, GLPI/EasyVista." },
  { icon: "fa-globe", title: "Réseau & Wi-Fi", text: "LAN, VLAN, VPN, dépannage sur site ou distant." },
  { icon: "fa-shield-halved", title: "Sécurité & Sauvegarde", text: "Antivirus, sauvegardes, bonnes pratiques." },
  { icon: "fa-screwdriver-wrench", title: "Maintenance poste", text: "Imagerie, nettoyage, remplacement pièces." },
  { icon: "fa-code", title: "Dev Web", text: "Symfony, Vue.js pour outils internes." },
  { icon: "fa-database", title: "Administration légère", text: "Scripts, bases, supervision basique." }
];

const gallery = [
  "/terre-afrique.svg", // placeholder local, remplace quand tu as l'image réelle
  "/carwash.svg", // placeholder CarWash à domicile
  "/SyriusPRO.jpeg", // visuel SyriusPro (place le fichier dans /public/SyriusPRO.jpeg)
  "/SiF.jpeg", // visuel bénévolat SIF (place le fichier dans /public/SiF.jpeg)
  "/E_Shop.jpeg" // image Eshop (place le fichier dans /public/E_Shop.jpeg)
];

const contacts = [
  { icon: "fa-phone", title: "Mobile", value: hero.phone },
  { icon: "fa-location-dot", title: "Localisation", value: hero.location },
  { icon: "fa-envelope", title: "Email", value: hero.email },
  { icon: "fa-globe", title: "Portfolio", value: "www.monportfolio.com" }
];

const navItems = ["Home", "About Me", "Services", "Gallery", "Contact Me"];
const activeIndex = ref(0);
const swiperEl = ref(null);
let swiperInstance = null;

const navigate = (index) => {
  if (swiperInstance) {
    swiperInstance.slideTo(index, 800, true);
  }
  activeIndex.value = index;
};

const onSlideChange = () => {
  activeIndex.value = swiperInstance?.activeIndex ?? 0;
};

const setupParallaxBg = () => {
  const handler = (e) => {
    const x = (e.clientX / window.innerWidth - 0.5) * 16;
    const y = (e.clientY / window.innerHeight - 0.5) * 16;
    document.documentElement.style.setProperty("--parallax-x", `${x}px`);
    document.documentElement.style.setProperty("--parallax-y", `${y}px`);
  };
  window.addEventListener("pointermove", handler);
  return () => window.removeEventListener("pointermove", handler);
};

let cleanupParallax = null;

onMounted(() => {
  cleanupParallax = setupParallaxBg();
  swiperInstance = new Swiper(swiperEl.value, {
    modules: [EffectCube, Mousewheel, Keyboard],
    effect: "cube",
    allowTouchMove: true,
    grabCursor: true,
    mousewheel: {
      enabled: true,
      forceToAxis: true,
      sensitivity: 1
    },
    keyboard: {
      enabled: true,
      onlyInViewport: true
    },
    cubeEffect: {
      shadow: true,
      slideShadows: true,
      shadowOffset: 20,
      shadowScale: 0.94
    }
  });
  swiperInstance.on("slideChange", onSlideChange);
});

onUnmounted(() => {
  swiperInstance?.off("slideChange", onSlideChange);
  swiperInstance?.destroy(true, false);
  if (cleanupParallax) cleanupParallax();
});
</script>

<template>
  <main>
    <aside>
      <ul class="Links">
        <li
          v-for="(item, idx) in navItems"
          :key="item"
          :class="{ activeLink: activeIndex === idx }"
          @click="navigate(idx)"
        >
          <i
            :class="[
              'fa-solid',
              idx === 0 ? 'fa-house' : idx === 1 ? 'fa-user' : idx === 2 ? 'fa-list' : idx === 3 ? 'fa-images' : 'fa-comments'
            ]"
          ></i>
          <p>{{ item }}</p>
        </li>
      </ul>
    </aside>

    <div class="swiper mySwiper" ref="swiperEl">
      <div class="swiper-wrapper">
        <div class="swiper-slide home-slide">
          <div class="HomeContent">
            <h1>Hello! Je suis <span class="stylized-name">{{ hero.name }}</span>,</h1>
            <h2>je suis <span class="proffesions">{{ hero.role }}</span></h2>
            <p class="heroline">
              {{ hero.summary }}
            </p>
            <div class="buttonGroup">
              <button>Embauchez-moi</button>
              <button @click="navigate(4)">Contactez Moi</button>
            </div>
          </div>
          <div class="SideImg">
            <div class="top-right-corner">
              <hr class="hr1" />
              <hr class="hr2" />
            </div>
            <img :src="hero.photo" alt="Portrait" />
            <div class="bottom-left-corner">
              <hr class="hr1" />
              <hr class="hr2" />
            </div>
          </div>
          <p class="slide-help">Défilez pour le diapo suivant <i class="fa-solid fa-chevron-right fa-shake"></i></p>
        </div>

        <div class="swiper-slide">
          <div class="about-us">
            <h1 class="heading">Moi</h1>
            <h3 class="sub-heading">Je suis {{ hero.name }}, <span class="proffesions">{{ hero.role }}</span></h3>
            <p class="aboutme-deatils">
              Technicien support et itinérant, habitué aux interventions sur site, au diagnostic réseau (LAN/Wi-Fi/VPN),
              et à la pédagogie pour accompagner les utilisateurs. Je mets l’accent sur la fiabilité, la documentation
              et la communication claire.
            </p>
            <div class="about-me-divison">
              <div class="about-me-table">
                <li v-for="item in aboutDetails" :key="item.label">
                  <span>{{ item.label }}:</span>{{ item.value }}
                </li>
                <div class="buttonGroup">
                  <button @click="navigate(2)">Voir mes services</button>
                  <button @click="navigate(4)">Contact</button>
                </div>
              </div>

              <div class="skill-bar">
                <li v-for="skill in skillBars" :key="skill.name">
                  <p>{{ skill.name }}</p>
                  <div class="bar">
                    <div class="active-bar" :style="{ width: skill.level + '%' }"></div>
                  </div>
                </li>
              </div>
            </div>
          </div>
        </div>

        <div class="swiper-slide services">
          <h1 class="heading">Services</h1>
          <div class="service" v-for="service in services" :key="service.title">
            <div class="service-icon"><i class="fa-solid" :class="service.icon"></i></div>
            <h2>{{ service.title }}</h2>
            <p>{{ service.text }}</p>
          </div>
        </div>

        <div class="swiper-slide gallery">
          <h1 class="heading">Gallery</h1>
          <div class="project" v-for="img in gallery" :key="img">
            <img :src="img" alt="project image" />
          </div>
        </div>

        <div class="swiper-slide contactMe">
          <h1 class="heading">Contact</h1>
          <div class="contactinfo" v-for="info in contacts" :key="info.title">
            <i class="fa-solid" :class="info.icon"></i>
            <h3>{{ info.title }}</h3>
            <p>{{ info.value }}</p>
          </div>
          <form>
            <h2>
              Envoyez-moi un message
              <div class="SocialLinks">
                <i class="fa-brands fa-linkedin"></i>
                <i class="fa-brands fa-github"></i>
                <i class="fa-brands fa-twitter"></i>
              </div>
            </h2>
            <input type="text" placeholder="Nom" />
            <input type="text" placeholder="Email" />
            <textarea rows="10" placeholder="Votre message..."></textarea>
            <button class="primary" type="button">Envoyez-moi</button>
          </form>
          <footer>
            <li>© 2025 {{ hero.name }}. Portfolio.</li>
          </footer>
        </div>
      </div>
    </div>
  </main>
</template>
