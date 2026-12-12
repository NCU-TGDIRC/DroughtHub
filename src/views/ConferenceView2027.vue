  <template>
  <div class="icqab-page">
    <!-- Page Header -->
    <div class="page-header position-relative text-center text-white">
      <div class="bg-overlay"></div>
      <b-container class="position-relative py-5">
        <p class="h4 fw-normal conference-date">{{ $t('conference2027.header.date') }}</p>
        <h1 class="display-4 fw-bold" v-html="$t('conference2027.header.title')"></h1>
        <h2 class="h1 fw-normal mt-3">{{ $t('conference2027.header.subtitle') }}</h2>
      </b-container>
    </div>

    <!-- Sticky Anchor Nav -->
    <div class="anchor-nav-bar">
      <b-container>
        <div class="anchor-nav-inner">
          <a href="#" @click.prevent="scrollToSection('section-accordion')" :class="['anchor-tab', { active: activeSection === 'accordion' }]">
            {{ $i18n.locale === 'zh-TW' ? '會議資訊' : 'Info' }}
          </a>
          <a href="#" @click.prevent="scrollToSection('section-registration')" :class="['anchor-tab', { active: activeSection === 'registration' }]">
            {{ $i18n.locale === 'zh-TW' ? '報名' : 'Register' }}
          </a>
          <a href="#" @click.prevent="scrollToSection('section-venue')" :class="['anchor-tab', { active: activeSection === 'venue' }]">
            {{ $i18n.locale === 'zh-TW' ? '地點' : 'Venue' }}
          </a>
        </div>
      </b-container>
    </div>

    <!-- Main Content -->
    <main class="py-5 bg-white">
      <b-container>
        <!-- Accordion -->
        <b-accordion id="section-accordion" class="mb-5 custom-accordion">
          <b-accordion-item v-for="(item, index) in sections" :key="index">
            <template #title>
              <h3 class="accordion-title-custom">{{ item.title }}</h3>
            </template>
            <div class="accordion-content-inner fs-5 fw-bolder">
              <div v-if="item.isEditorialBoard">
                <!-- Advisors Section -->
                <h4 class="mb-4" style="color: var(--color-primary); border-left: 5px solid var(--color-accent); padding-left: 15px;">Advisors</h4>
                <b-row class="mb-5">
                  <b-col
                    v-for="(advisor, idx) in item.content.advisors"
                    :key="'adv'+idx"
                    :lg="idx < 3 ? '12' : '3'"
                    :md="idx < 3 ? '12' : '6'"
                    class="mb-4"
                  >
                    <div class="advisor-hover-card">
                      <!-- 前三位：桌機水平排，觸控裝置垂直排 -->
                      <div v-if="idx < 3" class="d-flex align-items-center advisor-card-h">
                        <div class="me-3 member-img-container flex-shrink-0">
                          <img :src="getImageUrl(advisor.image)" :alt="advisor.name" class="img-fluid rounded-circle member-img shadow-sm">
                        </div>
                        <div class="advisor-info">
                          <h5 class="fw-bold mb-1" style="color: var(--color-primary);">{{ advisor.name }}</h5>
                          <small class="text-muted fw-normal advisor-role advisor-role-text">{{ advisor.title }}</small>
                        </div>
                      </div>
                      <!-- 其餘：固定垂直排 -->
                      <div v-else class="d-flex flex-column align-items-center text-center">
                        <div class="member-img-container mb-2 flex-shrink-0">
                          <img :src="getImageUrl(advisor.image)" :alt="advisor.name" class="img-fluid rounded-circle member-img shadow-sm">
                        </div>
                        <div class="advisor-info text-center">
                          <h5 class="fw-bold mb-1" style="color: var(--color-primary);">{{ advisor.name }}</h5>
                          <small class="text-muted fw-normal advisor-role advisor-role-text">{{ advisor.title }}</small>
                        </div>
                      </div>
                      <!-- Hover overlay（只在有 hover 能力的裝置顯示） -->
                      <div class="advisor-overlay">
                        <p class="overlay-name">{{ advisor.name }}</p>
                        <small class="overlay-role">{{ advisor.title }}</small>
                      </div>
                    </div>
                  </b-col>
                </b-row>

                <!-- Team Members Section -->
                <h4 class="mb-4" style="color: var(--color-primary); border-left: 5px solid var(--color-accent); padding-left: 15px;">Team Members</h4>
                <b-row>
                  <b-col md="6" lg="6" v-for="(member, idx) in item.content.teamMembers" :key="'mem'+idx" class="mb-4">
                    <div class="d-flex align-items-center p-3 border rounded shadow-sm bg-white h-100 member-card">
                      <div class="me-3 member-img-container-sm flex-shrink-0">
                        <img :src="getImageUrl(member.image)" :alt="member.name" class="img-fluid rounded member-img-sm">
                      </div>
                      <div>
                        <h6 class="fw-bold mb-1" style="color: var(--color-primary);">{{ member.name }}</h6>
                        <div class="small text-muted mb-1 fw-normal">{{ member.title }}</div>
                        <div class="small text-secondary fw-normal">{{ member.department }}</div>
                      </div>
                    </div>
                  </b-col>
                </b-row>
              </div>
              <div v-else-if="item.isSpeakers" class="speakers-2026">
                <h3 class="speakers-subtitle">{{ item.content.plenaryHeading }}</h3>
                <div class="spk-plenary">
                  <div v-for="(sp, spIdx) in item.content.plenary" :key="'pl'+spIdx" class="spk-card spk-card--plenary">
                    <div class="spk-avatar" aria-hidden="true"><i v-if="sp.placeholder" class="fas fa-user"></i><template v-else>{{ initials(sp.name) }}</template></div>
                    <div class="spk-body">
                      <h4 class="spk-name">
                        <a v-if="sp.link" :href="sp.link" target="_blank" rel="noopener noreferrer">{{ sp.name }}<i class="fas fa-external-link-alt spk-link-icon"></i></a>
                        <template v-else>{{ sp.name }}</template>
                        <span v-if="sp.credentials" class="spk-credentials">{{ sp.credentials }}</span>
                      </h4>
                      <p v-if="sp.title" class="spk-title">{{ sp.title }}</p>
                      <span class="spk-slot">{{ sp.slot }}</span>
                      <p class="spk-topic">{{ sp.topic }}</p>
                    </div>
                  </div>
                </div>
                <h3 class="speakers-subtitle">{{ item.content.sessionHeading }}</h3>
                <section v-for="(group, gIdx) in item.content.sessionGroups" :key="'sg'+gIdx" class="spk-group">
                  <h4 class="spk-group-title">{{ group.title }}</h4>
                  <p class="spk-group-time">{{ group.time }}</p>
                  <div class="spk-grid">
                    <div v-for="(sp, spIdx) in group.speakers" :key="'ss'+gIdx+'-'+spIdx" class="spk-card">
                      <h4 class="spk-name">
                        <a v-if="sp.link" :href="sp.link" target="_blank" rel="noopener noreferrer">{{ sp.name }}<i class="fas fa-external-link-alt spk-link-icon"></i></a>
                        <template v-else>{{ sp.name }}</template>
                      </h4>
                      <p v-if="sp.title" class="spk-title">{{ sp.title }}</p>
                      <p v-if="sp.topic" class="spk-topic">{{ sp.topic }}</p>
                    </div>
                  </div>
                </section>
              </div>
              <div v-else-if="item.isAgenda" class="agenda-container">
                <p>{{ item.content.heading }}</p>
                <!-- 會場與接駁車放在議程最上方，打開議程第一眼就看得到 -->
                <div v-if="item.content.venue || info.shuttle" class="agenda-logistics">
                  <p v-if="item.content.venue" class="agenda-venue"><i class="fas fa-map-marker-alt fa-fw"></i> {{ item.content.venue }}</p>
                  <div v-if="info.shuttle" class="agenda-shuttle">
                    <p class="agenda-shuttle-title"><i class="fas fa-bus fa-fw"></i> {{ info.shuttle.title }}</p>
                    <table class="agenda-shuttle-table">
                      <tbody>
                        <tr v-for="(ride, rideIdx) in info.shuttle.items" :key="'ride'+rideIdx">
                          <td class="shuttle-date">{{ ride.date }}</td>
                          <td class="shuttle-time">{{ ride.time }}</td>
                          <td>{{ ride.route }}</td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                </div>
                <template v-for="(day, dayIdx) in item.content.days" :key="'day'+dayIdx">
                  <h4 class="agenda-day-title">{{ day.title }}</h4>
                  <!-- items 為空時只顯示當天標題；draftItems 為暫存草稿，不會顯示 -->
                  <table v-if="day.items && day.items.length" class="agenda-table" style="width: 100%; table-layout: fixed;">
                    <thead>
                      <tr>
                        <th style="width: 20%;">{{ item.content.columns.time }}</th>
                        <th>{{ item.content.columns.event }}</th>
                      </tr>
                    </thead>
                    <tbody>
                      <tr v-for="(row, rowIdx) in day.items" :key="'row'+rowIdx" :class="{ 'break-row': row.type === 'break', 'meal-row': row.type === 'meal' }">
                        <td>{{ row.time }}</td>
                        <td>
                          <p v-if="row.label" class="agenda-label">{{ row.label }}</p>
                          <p v-if="row.title" class="agenda-title">{{ row.title }}</p>
                          <div v-if="row.event" v-html="row.event"></div>
                          <p v-for="(line, lineIdx) in row.lines" :key="'line'+lineIdx" v-html="line"></p>
                          <!-- 多個演講題目：整塊置中、內容靠左，讓 Topic 1/2 起點對齊 -->
                          <div v-if="row.topics" class="agenda-topics">
                            <p v-for="(topic, topicIdx) in row.topics" :key="'topic'+topicIdx" v-html="topic"></p>
                          </div>
                          <table v-if="row.guests" style="width: 100%; margin-top: 10px;">
                            <tbody>
                              <tr>
                                <td v-for="(guest, guestIdx) in row.guests" :key="'guest'+guestIdx" class="agenda-guest" :style="{ width: (100 / row.guests.length) + '%' }">
                                  <span class="agenda-guest-name">{{ splitGuest(guest).name }}</span>
                                  <span v-if="splitGuest(guest).title" class="agenda-guest-title">{{ splitGuest(guest).title }}</span>
                                </td>
                              </tr>
                            </tbody>
                          </table>
                          <table v-if="row.speakers" class="speaker-table">
                            <thead>
                              <tr>
                                <th>{{ item.content.speakerColumns.speaker }}</th>
                                <th>{{ item.content.speakerColumns.topic }}</th>
                              </tr>
                            </thead>
                            <tbody>
                              <tr v-for="(speaker, spIdx) in row.speakers" :key="'sp'+spIdx">
                                <td :colspan="speaker.type === 'discussion' ? 2 : null">{{ speaker.name }}<small v-if="speaker.affiliation">{{ speaker.affiliation }}</small></td>
                                <td v-if="speaker.type !== 'discussion'">{{ speaker.topic }}</td>
                              </tr>
                            </tbody>
                          </table>
                        </td>
                      </tr>
                    </tbody>
                  </table>
                </template>
                <p v-if="item.content.note">{{ item.content.note }}</p>
              </div>
              <div v-else-if="!item.isStructured" v-html="item.content"></div>
              <div v-else>
                <p v-html="item.content.intro"></p>
                <ul class="styled-list">
                  <li v-for="(detail, detailIndex) in item.content.details" :key="detailIndex">
                    <b>{{ detail.label }}</b><br>
                    <div v-if="detail.value" v-html="detail.value"></div>
                    <div v-if="detail.isOrganizer">
                      <div v-for="(org, orgIndex) in detail.items" :key="orgIndex" class="d-flex align-items-center mb-3">
                        <div class="logo-container me-3">
                          <img :src="getImageUrl(org.logo)" :alt="org.alt" :style="org.style">
                        </div>
                        <a v-if="org.url" :href="org.url" target="_blank" rel="noopener noreferrer">{{ org.name }}</a>
                        <span v-else >{{ org.name }}</span>
                      </div>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </b-accordion-item>
        </b-accordion>

        <!-- Info Sections -->
        <div class="info-sections mt-5">
          <!-- New Registration Section -->
          <div id="section-registration" class="registration-section my-5 py-5 fade-in-section">
            <b-card no-body class="shadow-lg border-0 overflow-hidden registration-card-gradient">
              <b-row no-gutters>
                <b-col md="7" class="p-5 d-flex flex-column justify-content-center">
                  <h3 class="mb-4 fs-2 fw-bold" style="color: var(--color-primary);">{{ $t('conference2027.registration.title') }}</h3>
                  <p class="text-muted mb-4 fs-5">
                    {{ $t('conference2027.registration.description') }}
                  </p>
                  <div class="mb-4 d-flex align-items-center flex-wrap">
                    <b-button :href="info.registration.url" target="_blank" size="lg" class="me-3 mb-2 btn-register-primary">
                      <i class="fas fa-edit me-2"></i> {{ $t('conference2027.registration.button_register') }}
                    </b-button>
                    <b-button :href="info.registration.inquiryUrl" target="_blank" size="lg" class="mb-2 btn-contact">
                      <i class="fas fa-question-circle me-2"></i> {{ $t('conference2027.registration.button_inquiry') }}
                    </b-button>
                  </div>
                  <hr class="my-4">
                  <div>
                    <h5 class="h5 text-uppercase text-muted mb-3">{{ $t('conference2027.registration.contact_title') }}</h5>
                    <a href="mailto:tgdirc.ncu@gmail.com" class="link-dark text-decoration-none contact-link">
                      <i class="fas fa-envelope me-2" style="color: var(--color-accent);"></i>
                      <span class="fs-5">tgdirc.ncu@gmail.com</span>
                    </a>
                  </div>
                </b-col>
                <b-col md="5" class="d-flex align-items-center justify-content-center p-5 registration-qr-panel">
                  <div class="text-center">
                    <img :src="getImageUrl('qr/qr-registration-2027.png')" :alt="$t('conference2027.registration.qr_alt')" class="qr-code-large img-fluid rounded">
                    <p class="text-muted small mt-3">{{ $t('conference2027.registration.qr_caption') }}</p>
                  </div>
                </b-col>
              </b-row>
            </b-card>
          </div>
          
          <!-- Online Meeting Link Section (commented out: no online meeting currently) -->
          <!--
          <div class="registration-section my-5 py-5">
            <b-card no-body class="shadow-lg border-0 overflow-hidden">
              <b-row no-gutters>
                <b-col md="12" class="p-5 d-flex flex-column justify-content-center">
                  <h3 class="mb-4 fs-2 fw-bold" style="color: var(--color-primary);">{{ $t('conference2027.online_participation.title') }}</h3>
                  <p class="text-muted mb-4 fs-5">
                    {{ $t('conference2027.online_participation.description') }}
                  </p>
                  <div class="mb-4 d-flex align-items-center flex-wrap">
                    <b-button href="https://meet.google.com/cnk-huti-jzq" target="_blank" size="lg" class="me-3 mb-2 btn-online-meeting">
                      <i class="fas fa-video me-2"></i> {{ $t('conference2027.online_participation.button_link') }}
                    </b-button>
                  </div>
                </b-col>
              </b-row>
            </b-card>
          </div>
          -->

          
          <b-row id="section-venue" class="py-5 fade-in-section">
            <b-col>
              <h4 class="accordion-title-custom mb-4 fs-2">{{ $t('conference2027.venue.title') }}</h4>
              <b-row>
                <b-col>
                  <div class="h5 fw-bold text-primary mb-3">{{ info.host.venue }}</div>

                  <div class="d-flex mb-3">
                    <div class="venue-icon-wrapper"><i class="fas fa-chalkboard-teacher fa-fw"></i></div>
                    <div>
                      <h5 class="h5 mb-1 fw-bold">{{ $t('conference2027.venue.main_hall_title') }}</h5>
                      <p class="text-muted mb-0 h6">{{ info.host.mainVenue }}</p>
                    </div>
                  </div>

                  <div v-if="info.shuttle" class="d-flex mb-3">
                    <div class="venue-icon-wrapper"><i class="fas fa-bus fa-fw"></i></div>
                    <div>
                      <h5 class="h5 mb-1 fw-bold">{{ info.shuttle.title }}</h5>
                      <p v-for="(ride, rideIdx) in info.shuttle.items" :key="'vride'+rideIdx" class="text-muted mb-0 h6">
                        {{ ride.date }} {{ ride.time }}｜{{ ride.route }}
                      </p>
                    </div>
                  </div>

                  <h5 class="h5 mt-4 mb-2">{{ $t('conference2027.venue.host_by') }}</h5>
                  <ul class="list-unstyled host-list">
                    <li v-for="host in info.host.hosts" :key="host.name" class="d-flex align-items-center mb-2">
                      <div class="logo-container me-2">
                        <img :src="getImageUrl(host.logo)" :alt="host.alt" :style="host.style">
                      </div>
                      <a v-if="host.url" :href="host.url" target="_blank" rel="noopener noreferrer">{{ host.name }}</a>
                      <span v-else>{{ host.name }}</span>
                    </li>
                  </ul>

                  <h5 class="h5 mt-4 mb-2">{{ $t('conference2027.venue.co_hosted_by') }}</h5>
                  <ul class="list-unstyled host-list" v-if="info.host.coHosts">
                    <li v-for="coHost in info.host.coHosts" :key="coHost.name" class="d-flex align-items-center mb-2">
                      <div class="logo-container me-2">
                        <img :src="getImageUrl(coHost.logo)" :alt="coHost.alt" :style="coHost.style">
                      </div>
                      <a v-if="coHost.url" :href="coHost.url" target="_blank" rel="noopener noreferrer">{{ coHost.name }}</a>
                      <span v-else>{{ coHost.name }}</span>
                    </li>
                  </ul>

                  <h5 class="h5 mt-4 mb-2">{{ $t('conference2027.venue.advised_by') }}</h5>
                  <ul class="list-unstyled host-list" v-if="info.host.advisors">
                    <li
                      v-for="advisor in info.host.advisors"
                      :key="advisor.name"
                      class="d-flex align-items-center mb-2"
                    >
                      <div class="logo-container me-2">
                        <img :src="getImageUrl(advisor.logo)" :alt="advisor.alt" :style="advisor.style">
                      </div>
                      <a v-if="advisor.url" :href="advisor.url" target="_blank" rel="noopener noreferrer">{{ advisor.name }}</a>
                      <span v-else>{{ advisor.name }}</span>
                    </li>
                  </ul>
                </b-col>
              </b-row>
              <b-row class="mt-4">
                <b-col cols="6" class="mb-4">
                  <b-card no-body class="shadow-sm map-card">
                    <b-card-header>{{ $t('conference2027.venue.surroundings_map') }}</b-card-header>
                    <img :src="getImageUrl('maps/surroundings-map.jpg')" :alt="$t('conference2027.venue.surroundings_map')" class="img-fluid">
                  </b-card>
                </b-col>
                <b-col cols="6" class="mb-4">
                  <b-card no-body class="shadow-sm map-card">
                    <b-card-header>{{ $t('conference2027.venue.campus_map') }}</b-card-header>
                    <img :src="getImageUrl('maps/campus-map.jpg')" :alt="$t('conference2027.venue.campus_map')" class="img-fluid">
                  </b-card>
                </b-col>
              </b-row>
              <b-row class="mt-5">
                <b-col lg="8" offset-lg="2">
                  <div class="ratio ratio-16x9 rounded shadow-sm">
                     <iframe :src="info.location.mapUrl" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
                  </div>
                </b-col>
              </b-row>
            </b-col>
          </b-row>
        </div>
      </b-container>
    </main>

    <!-- Floating Register Button -->
    <transition name="fade">
      <a v-if="showBackToTop" :href="info.registration.url" target="_blank" rel="noopener noreferrer" class="floating-register-btn" :aria-label="$i18n.locale === 'zh-TW' ? '立即報名' : 'Register'">
        <i class="fas fa-edit me-1"></i>
        {{ $i18n.locale === 'zh-TW' ? '立即報名' : 'Register' }}
      </a>
    </transition>

    <!-- Back to Top Button -->
    <transition name="fade">
      <button v-if="showBackToTop" @click="scrollToTop" class="back-to-top-btn" aria-label="Back to top">
        <i class="fas fa-chevron-up"></i>
      </button>
    </transition>
  </div>
</template>

<script>
export default {
  name: 'ConferenceView2027',
  data() {
    return {
      showBackToTop: false,
      activeSection: 'accordion',
      observer: null
    }
  },
  computed: {
    sections() {
      return this.$tm('conference2027.sections');
    },
    info() {
      return this.$tm('conference2027.info');
    }
  },
  mounted() {
    this.loadCalendarScript();
    window.addEventListener('scroll', this.handleScroll);
    this.setupFadeIn();
  },
  beforeUnmount() {
    this.removeCalendarScript();
    window.removeEventListener('scroll', this.handleScroll);
    if (this.observer) this.observer.disconnect();
  },
  methods: {
    handleScroll() {
      this.showBackToTop = window.scrollY > 300;
      const offset = 120;
      const sections = [
        { id: 'section-accordion', key: 'accordion' },
        { id: 'section-registration', key: 'registration' },
        { id: 'section-venue', key: 'venue' }
      ];
      const scrollY = window.scrollY + offset;
      for (let i = sections.length - 1; i >= 0; i--) {
        const el = document.getElementById(sections[i].id);
        if (el && el.offsetTop <= scrollY) {
          this.activeSection = sections[i].key;
          break;
        }
      }
    },
    scrollToTop() {
      window.scrollTo({ top: 0, behavior: 'smooth' });
    },
    scrollToSection(id) {
      const el = document.getElementById(id);
      if (el) {
        const offset = 80;
        const y = el.getBoundingClientRect().top + window.scrollY - offset;
        window.scrollTo({ top: y, behavior: 'smooth' });
      }
    },
    setupFadeIn() {
      this.observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            entry.target.classList.add('visible');
            this.observer.unobserve(entry.target);
          }
        });
      }, { threshold: 0.08 });
      document.querySelectorAll('.fade-in-section').forEach(el => {
        this.observer.observe(el);
      });
    },
    // "Venkataraman (Venkat) Lakshmi" → "VL": first and last word, ignoring a parenthesised nickname
    initials(name) {
      const words = name.replace(/\(.*?\)/g, ' ').trim().split(/\s+/);
      return (words[0][0] + (words.length > 1 ? words[words.length - 1][0] : '')).toUpperCase();
    },
    // "Name (Title)" / "姓名（頭銜）" → { name, title }; strings without a trailing bracket stay whole
    splitGuest(guest) {
      const m = /^(.+?) \((.*)\)$/.exec(guest) || /^(.+?)（(.*)）$/.exec(guest);
      return m ? { name: m[1], title: m[2] } : { name: guest, title: '' };
    },
    getImageUrl(imageName) {
      if (!imageName) return '';
      try { return require(`@/assets/${imageName}`); } catch (e) { console.error(e); return ''; }
    },
    loadCalendarScript() {
      const calendarScriptId = 'google-calendar-script';
      const calendarStyleId = 'google-calendar-style';

      if (document.getElementById(calendarScriptId)) {
        this.initializeCalendarButton();
        return;
      }

      const style = document.createElement('link');
      style.id = calendarStyleId;
      style.href = 'https://calendar.google.com/calendar/scheduling-button-script.css';
      style.rel = 'stylesheet';
      document.head.appendChild(style);

      const script = document.createElement('script');
      script.id = calendarScriptId;
      script.src = 'https://calendar.google.com/calendar/scheduling-button-script.js';
      script.async = true;
      script.onload = () => {
        this.initializeCalendarButton();
      };
      document.head.appendChild(script);
    },
    initializeCalendarButton() {
      console.log('initializeCalendarButton called.');
      console.log('window.calendar:', window.calendar);
      console.log('window.calendar.schedulingButton:', window.calendar ? window.calendar.schedulingButton : 'N/A');
      console.log('this.$refs.calendarButton:', this.$refs.calendarButton);

      if (window.calendar && window.calendar.schedulingButton && this.$refs.calendarButton) {
        console.log('Attempting to load Google Calendar button...');
        window.calendar.schedulingButton.load({
          url: 'https://calendar.google.com/calendar/appointments/schedules/AcZssZ3J7AjNiv6lQZAEbQdYpk6S9tt_V85U5-NGhv_PsPOGOIay3Ncl-0AV6CI-MnteGDnskLu_HYFV?gv=true', // Changed URL to avoid previous error in case of bad URL
          color: '#039BE5',
          label: '進行預約',
          target: this.$refs.calendarButton,
        });
        console.log('Google Calendar button load attempt complete.');
      } else {
        console.warn('Google Calendar button not loaded. Missing dependencies or target element.');
      }
    },
    removeCalendarScript() {
      const calendarScriptId = 'google-calendar-script';
      const calendarStyleId = 'google-calendar-style';
      const script = document.getElementById(calendarScriptId);
      const style = document.getElementById(calendarStyleId);
      if (script) {
        script.remove();
      }
      if (style) {
        style.remove();
      }
    }
  }
}
</script>


<style scoped>
/* --- Font Awesome Icons (if not globally imported) --- */
@import url('https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css');

/* --- Page Styles (Unchanged) --- */
.page-header { background-image: url('../assets/media/icqab-bg.jpg'); background-size: cover; background-position: center; padding-top: 50px; }
.bg-overlay { background-color: var(--color-hero-overlay); }
.qr-code { max-width: 180px; }
.venue-icon-wrapper { font-size: 1.5rem; color: var(--bs-primary); padding-top: 5px; margin-right: 1rem; }

/* --- Anchor Nav Bar --- */
.anchor-nav-bar {
  position: sticky;
  top: 56px;
  z-index: 900;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--color-border);
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}

.anchor-nav-inner {
  display: flex;
  gap: 0;
  overflow-x: auto;
  scrollbar-width: none;
}

.anchor-nav-inner::-webkit-scrollbar { display: none; }

.anchor-tab {
  padding: 0.75rem 1.25rem;
  font-size: 0.9rem;
  font-weight: 600;
  color: #555;
  text-decoration: none;
  white-space: nowrap;
  border-bottom: 3px solid transparent;
  transition: color 0.2s ease, border-color 0.2s ease;
}

.anchor-tab:hover {
  color: var(--color-primary);
}

.anchor-tab.active {
  color: var(--color-primary);
  border-bottom-color: var(--color-primary);
}

/* --- Fade-in Sections --- */
.fade-in-section {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in-section.visible {
  opacity: 1;
  transform: translateY(0);
}

/* --- Floating Register Button --- */
.floating-register-btn {
  position: fixed;
  bottom: 5rem;
  right: 2rem;
  height: 48px;
  padding: 0 1.25rem;
  border-radius: 24px;
  background-color: var(--color-accent);
  color: #fff !important;
  font-weight: 700;
  font-size: 0.9rem;
  text-decoration: none;
  display: flex;
  align-items: center;
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
  transition: background-color 0.3s ease, transform 0.3s ease;
  z-index: 1000;
}

.floating-register-btn:hover {
  background-color: var(--color-accent-dark);
  transform: translateY(-3px);
  color: #fff !important;
}

/* --- Page background gradient --- */
.icqab-page main {
  background: linear-gradient(180deg, #ffffff 0%, #f0f5ff 45%, #ffffff 100%) !important;
}

/* --- Custom Accordion Styles --- */
.custom-accordion {
  border: 1px solid var(--color-border);
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 5px 15px rgba(0,0,0,0.05);
}
.custom-accordion :deep(.accordion-item) {
  border-bottom: 1px solid var(--color-border);
  background-color: transparent;
}
.custom-accordion :deep(.accordion-item:last-child) {
  border-bottom: none;
}
.custom-accordion :deep(.accordion-button) {
  padding: 20px 25px;
  background-color: #f8f9fa;
  border-left: 4px solid transparent;
  transition: background-color 0.25s ease, border-left-color 0.25s ease, padding-left 0.25s ease;
}
.custom-accordion :deep(.accordion-button:hover) {
  background-color: #eef3ff;
  border-left-color: var(--color-primary);
  padding-left: 21px;
}
.custom-accordion :deep(.accordion-button:focus) {
  box-shadow: none;
  border-color: rgba(0,0,0,.125);
}
.custom-accordion :deep(.accordion-button:not(.collapsed)) {
  color: var(--color-primary);
  background-color: #eef3ff;
  border-left-color: var(--color-primary);
  padding-left: 21px;
  box-shadow: none;
}
.accordion-title-custom {
  margin: 0;
  font-size: var(--fs-h5);
  color: var(--color-primary);
  font-weight: 700;
  letter-spacing: 0.03em;
}

.accordion-content-inner {
  padding: 25px;
  font-size: var(--fs-h6);
  font-weight: 300;
  line-height: 1.8;
  background-color: #fff;
}

/* --- :deep selector to style v-html content --- */
:deep(.accordion-content-inner p) { margin-bottom: 1rem; font-size: var(--fs-h6) !important; }
:deep(.accordion-content-inner ol) { padding-left: 2rem; }
:deep(.accordion-content-inner li) { margin-bottom: 1rem; }
:deep(.accordion-content-inner strong) { color: #212529; }
:deep(.accordion-content-inner ul a) { font-weight: bold; color: var(--color-link); text-decoration: underline; transition: color 0.3s; }
:deep(.accordion-content-inner ul a:hover) { color: #007bff; }

/* New: Speaker subtitle style */
:deep(.speakers-subtitle) {
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--color-primary);
  margin-top: 2.5rem;
  margin-bottom: 1.5rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid var(--color-primary);
}

/* Reusable .accent-box style */
:deep(.accent-box) {
  margin-bottom: 2rem;
  padding: 1.5rem;
  border-left: 4px solid #007bff;
  background-color: #f8f9fa;
  border-radius: 0 8px 8px 0;
}
:deep(.accent-box h4) {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--color-primary);
  margin-top: 0;
  margin-bottom: 0.75rem;
}
:deep(.accent-box p) {
  margin-bottom: 0;
  line-height: 1.7;
  font-size: 1.1rem;
  font-weight: 500;
}

:deep(.accordion-content-inner .themes-list) { list-style-type: none; padding-left: 0; margin-top: 2rem; }
:deep(.accordion-content-inner .themes-list li.accent-box) {
  margin-bottom: 2rem;
  padding: 1.5rem;
  border-left: 4px solid #007bff;
  background-color: #f8f9fa;
  border-radius: 0 8px 8px 0;
}
:deep(.accordion-content-inner .themes-list h4) { font-size: 1.25rem; font-weight: 600; color: var(--color-primary); margin-top: 0; margin-bottom: 0.75rem; }
:deep(.accordion-content-inner .themes-list p) { margin-bottom: 0; line-height: 1.7; font-size: 1.2rem; font-weight: 600; }

:deep(.accordion-content-inner .styled-list) { list-style-type: revert; padding-left: 25px; }

/* 議程表字級：全表統一基準大小，再用粗細與顏色區分層次（容器的 fw-bolder 不套用到議程內文） */
:deep(.accordion-content-inner .agenda-table) { width: 100%; border-collapse: collapse; margin-bottom: 2rem; font-size: 1.05rem; }
:deep(.accordion-content-inner .agenda-table th),
:deep(.accordion-content-inner .agenda-table td) { border: 1px solid #dee2e6; padding: 8px 12px; text-align: center; vertical-align: middle; font-weight: 500; }
:deep(.accordion-content-inner .agenda-table p) { font-size: 1em !important; font-weight: 500; margin-bottom: 0.6rem; }
:deep(.accordion-content-inner .agenda-table > tbody > tr > td:first-child) { font-weight: 600; font-variant-numeric: tabular-nums; }
:deep(.accordion-content-inner .agenda-table thead th) { background-color: var(--color-primary); color: white; font-weight: 600; }
:deep(.accordion-content-inner .agenda-table .break-row) { background-color: #e9ecef; }
:deep(.accordion-content-inner .agenda-table .meal-row) { background-color: #d1ecf1; }
:deep(.accordion-content-inner .agenda-table .break-row > td),
:deep(.accordion-content-inner .agenda-table .meal-row > td) { font-weight: 600; }
:deep(.accordion-content-inner .agenda-table .agenda-title) { font-size: 1.15em !important; font-weight: 700; color: var(--color-primary); }
:deep(.accordion-content-inner .agenda-table .agenda-label) { font-size: 1.15em !important; font-weight: 700; color: #c62828; }
/* 開幕來賓：姓名一行、頭銜下一行，全部從頂端對齊，讓四格看起來一樣齊 */
:deep(.accordion-content-inner .agenda-table td.agenda-guest) { vertical-align: top; }
:deep(.accordion-content-inner .agenda-table .agenda-guest-name) { display: block; font-weight: 700; }
:deep(.accordion-content-inner .agenda-table .agenda-guest-title) { display: block; margin-top: 4px; }
:deep(.accordion-content-inner .agenda-table .speaker-table) { font-size: 0.95em; }
:deep(.accordion-content-inner .agenda-table .speaker-table th) { font-size: 1em; font-weight: 600; }
:deep(.accordion-content-inner .agenda-table .speaker-table td:first-child) { font-weight: 600; vertical-align: middle; }
/* 講者表沿用 .speaker-table 的靠左、靠上對齊，避免被上方 agenda-table 的置中覆蓋 */
:deep(.accordion-content-inner .agenda-table .speaker-table th),
:deep(.accordion-content-inner .agenda-table .speaker-table td) { text-align: left; vertical-align: top; }
/* 固定寬度並置中，讓不同場次的 Topic 左緣對齊在同一條線上 */
:deep(.accordion-content-inner .agenda-table .agenda-topics) { width: 80%; margin: 0 auto; text-align: left; }

/* --- 議程：會場與接駁車 --- */
.agenda-logistics { margin: 0 0 1.5rem; padding: 1rem 1.25rem; border: 1px solid #dee2e6; border-left: 4px solid var(--color-primary); border-radius: 8px; background: #f8fafc; }
.agenda-logistics .agenda-venue { font-size: 1.1rem !important; font-weight: 700; color: var(--color-primary); margin: 0 0 0.75rem !important; }
.agenda-shuttle { padding-top: 0.75rem; border-top: 1px solid #e3e8ef; }
.agenda-shuttle .agenda-shuttle-title { font-size: 1.1rem !important; font-weight: 700; color: var(--color-primary); margin: 0 0 0.5rem !important; }
.agenda-shuttle-table { border-collapse: collapse; font-weight: 500; font-size: 1.05rem; }
.agenda-shuttle-table td { padding: 0.25rem 1.5rem 0.25rem 0; vertical-align: top; }
.agenda-shuttle-table .shuttle-date { white-space: nowrap; }
.agenda-shuttle-table .shuttle-time { font-weight: 700; font-variant-numeric: tabular-nums; white-space: nowrap; }

/* --- 2026 Speakers：主講者卡片 + 依場次分組的講者卡片 --- */
.speakers-2026 { font-weight: 400; }
.speakers-2026 .spk-plenary { display: grid; gap: 1rem; margin-bottom: 2.5rem; }
.speakers-2026 .spk-card { background: #fff; border: 1px solid #e3e8ef; border-radius: 10px; padding: 1.1rem 1.25rem; }
.speakers-2026 .spk-card--plenary { display: flex; gap: 1.1rem; align-items: flex-start; border-left: 4px solid var(--color-primary); background: #f8fafc; }
.speakers-2026 .spk-avatar {
  flex: none; width: 56px; height: 56px; border-radius: 50%; background: var(--color-primary); color: #fff;
  display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 1.1rem; letter-spacing: 0.04em;
}
.speakers-2026 .spk-body { min-width: 0; }
.speakers-2026 .spk-name { font-size: 1.3rem !important; font-weight: 700; color: var(--color-primary); margin: 0 0 0.3rem; line-height: 1.3; }
.speakers-2026 .spk-name a { color: inherit; text-decoration: none; }
.speakers-2026 .spk-name a:hover { text-decoration: underline; }
.speakers-2026 .spk-link-icon { font-size: 0.6em; margin-left: 0.4rem; opacity: 0.55; vertical-align: middle; }
.speakers-2026 .spk-credentials { display: inline-block; margin-left: 0.5rem; font-size: 0.8rem; font-weight: 500; color: #6c757d; letter-spacing: 0.02em; }
.speakers-2026 .spk-title { font-size: 0.95rem !important; font-weight: 400; color: #5a6270; line-height: 1.55; margin: 0 0 0.75rem !important; }
.speakers-2026 .spk-slot {
  display: inline-block; margin-bottom: 0.5rem; padding: 0.2rem 0.75rem; border-radius: 999px;
  font-size: 0.8rem; font-weight: 700; letter-spacing: 0.03em; color: var(--color-primary); background: #e6edf6;
}
.speakers-2026 .spk-topic { font-size: 1.02rem !important; font-weight: 500; color: #212529; line-height: 1.55; margin: 0 !important; }
.speakers-2026 .spk-group { margin-bottom: 2rem; }
.speakers-2026 .spk-group-title { font-size: 1.15rem !important; font-weight: 700; color: var(--color-primary); margin: 0 0 0.15rem; }
.speakers-2026 .spk-group-time { font-size: 0.9rem !important; font-weight: 500; color: #6c757d; margin: 0 0 0.9rem !important; }
.speakers-2026 .spk-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1rem; }

/* --- Back to Top Button --- */
.back-to-top-btn {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background-color: var(--color-primary);
  color: white;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.1rem;
  box-shadow: 0 4px 15px rgba(0,0,0,0.25);
  transition: all 0.3s ease;
  z-index: 1000;
}
.back-to-top-btn:hover {
  background-color: var(--color-accent);
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(0,0,0,0.3);
}
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

/* --- Registration Section Styles --- */
.qr-code-large {
  max-width: 220px;
  border: 6px solid white;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}
/* --- Registration Card Gradient --- */
.registration-card-gradient {
  background: linear-gradient(135deg, #eef3ff 0%, #f5f8ff 60%, #ffffff 100%) !important;
  border-left: 5px solid var(--color-primary) !important;
}
.registration-qr-panel {
  background: linear-gradient(135deg, #dde8f8 0%, #eef3ff 100%) !important;
}

.btn-register-primary {
  background-color: var(--color-primary);
  border-color: var(--color-primary);
  color: #fff !important;
  font-weight: 700;
  transition: all 0.3s ease;
}
.btn-register-primary:hover {
  background-color: var(--color-accent);
  border-color: var(--color-accent);
  color: #fff !important;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
.btn-contact {
  background-color: transparent;
  border-color: var(--color-primary);
  color: var(--color-primary) !important;
  transition: all 0.3s ease;
}
.btn-contact:hover {
  background-color: var(--color-primary);
  border-color: var(--color-primary);
  color: #fff !important;
  transform: translateY(-2px);
}
.contact-link:hover {
  color: var(--color-accent) !important;
}

.btn-online-meeting {
  background-color: #039BE5;
  border-color: #039BE5;
  color: white;
  transition: all 0.3s ease;
}

.btn-online-meeting:hover {
  background-color: #0277bd;
  border-color: #0277bd;
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(0,0,0,0.15);
}
/* 巢狀講者表格的樣式 */
.speaker-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

/* 表格標題 (th) 和儲存格 (td) 的通用樣式 */
.speaker-table th, 
.speaker-table td {
  padding: 10px 8px; /* 增加上下內邊距，讓文字更舒適 */
  text-align: left;    /* 確保所有文字都靠左對齊 */
  vertical-align: top;
}

/* 標題列的專屬樣式 */
.speaker-table th {
  border-bottom: 2px solid #ddd; /* 標題底部的分隔線加粗 */
  font-size: 0.95em;
  color: #333;
}

/* 內容儲存格的樣式 */
.speaker-table td {
  border-top: 1px solid #eee; /* 講者之間的分隔線 */
}

.speaker-table tr:first-child td {
  border-top: none; /* 第一位講者上方不需要分隔線 */
}

/* 第一欄 (講者) 的寬度設定 */
.speaker-table td:first-child,
.speaker-table th:first-child {
  width: 40%; 
}

/* 講者職稱的樣式 */
.speaker-table small {
  display: block;
  font-weight: normal;
  color: #666;
  margin-top: 3px;
}

.logo-container {
  width: 45px;
  height: 45px;
  flex-shrink: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

.logo-container img {
  max-width: 100% !important;
  max-height: 100% !important;
  width: auto !important;
  height: auto !important;
  object-fit: contain;
}

/* Editorial Board Styles */
.advisor-hover-card {
  position: relative;
  overflow: hidden;
  border-radius: 14px;
  background: #fff;
  border: 1px solid var(--color-border);
  padding: 1.25rem;
  height: 100%;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: box-shadow 0.3s ease, transform 0.3s ease;
}

.advisor-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 1.25rem;
  background: linear-gradient(to top, rgba(0, 28, 56, 0.93) 0%, rgba(0, 28, 56, 0.55) 55%, transparent 100%);
  transform: translateY(100%);
  transition: transform 0.35s cubic-bezier(0.4, 0, 0.2, 1);
  border-radius: 14px;
  pointer-events: none;
}

.overlay-name {
  font-weight: 700;
  font-size: var(--fs-h6);
  color: #fff;
  margin-bottom: 0.3rem;
}

.overlay-role {
  font-size: 0.82rem;
  color: rgba(255, 255, 255, 0.85);
  white-space: pre-line;
  line-height: 1.5;
  display: block;
}

/* 有 hover 能力的裝置（桌機接滑鼠）才啟用 overlay 效果 */
@media (hover: hover) {
  .advisor-hover-card:hover {
    box-shadow: 0 8px 24px rgba(0, 51, 102, 0.15);
    transform: translateY(-3px);
  }
  .advisor-hover-card:hover .advisor-overlay {
    transform: translateY(0);
  }
  .advisor-role-text {
    display: none;
  }
}

.advisor-info {
  flex: 1;
  min-width: 0;
}

.advisor-info h5 {
  overflow-wrap: break-word;
  word-break: break-word;
  hyphens: auto;
  line-height: 1.3;
}

.advisor-role-text {
  font-size: 0.75rem;
  line-height: 1.4;
  display: -webkit-box;
  -webkit-line-clamp: 5;
  -webkit-box-orient: vertical;
  overflow: hidden;
  white-space: normal;
}

.advisor-role {
  display: block;
  white-space: pre-line;
  line-height: 1.5;
  overflow-wrap: break-word;
  word-break: keep-all;
}

@media (max-width: 991.98px) {
  .advisor-card-h {
    flex-direction: column;
    align-items: center;
    text-align: center;
  }
  .advisor-card-h .member-img-container {
    margin-right: 0 !important;
    margin-bottom: 0.75rem;
  }
}

.member-img-container {
  width: 100px;
  height: 100px;
  flex-shrink: 0;
}

.member-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border: 3px solid #fff;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

.member-img-container-sm {
  width: 80px;
  height: 80px;
}

.member-img-sm {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.member-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  border: 1px solid #eee;
}

.member-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 15px rgba(0,0,0,0.1) !important;
  border-color: var(--color-accent);
}

:deep(.abstract-submit-btn) {
  display: inline-block;
  background-color: var(--color-primary);
  color: #fff !important;
  padding: 13px 40px;
  border-radius: 5px;
  font-size: 1rem;
  font-weight: 600;
  text-decoration: none !important;
  letter-spacing: 0.04em;
  border: 2px solid var(--color-primary);
  transition: background-color 0.25s ease, color 0.25s ease;
}
:deep(.abstract-submit-btn:hover) {
  background-color: #fff;
  color: var(--color-primary) !important;
}

/* ── Abstract Submission Section ── */
:deep(.abstract-submission-section) { font-weight: 400; }
:deep(.section-intro-text) { font-size: 1.05rem; color: #495057; line-height: 1.75; margin-bottom: 1.5rem; }

:deep(.info-blocks-row) { display: flex; gap: 1.25rem; margin-bottom: 2rem; flex-wrap: wrap; }
:deep(.info-date-card) {
  flex: 1; min-width: 220px;
  display: flex; align-items: center; gap: 1rem;
  padding: 1.1rem 1.4rem; border-radius: 10px;
  background: #f8f9fa; border-left: 4px solid var(--color-primary);
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}
:deep(.info-date-card.accent) { border-left-color: var(--color-accent); background: #fdf9f5; }
:deep(.info-date-icon) { font-size: 1.5rem; color: var(--color-primary); flex-shrink: 0; }
:deep(.info-date-card.accent .info-date-icon) { color: var(--color-accent); }
:deep(.info-date-label) { font-size: 0.78rem; text-transform: uppercase; letter-spacing: 0.07em; color: #6c757d; margin-bottom: 4px; font-weight: 600; }
:deep(.info-date-value) { font-size: 1.05rem; font-weight: 700; color: var(--color-primary); }
:deep(.date-red) { color: #dc3545 !important; }

:deep(.subsection-heading) {
  font-size: 1.1rem; font-weight: 700; color: var(--color-primary);
  border-bottom: 2px solid #e9ecef; padding-bottom: 0.5rem;
  margin: 2rem 0 1.1rem;
}

:deep(.format-req-list) {
  list-style: none; padding: 0; margin-bottom: 1.5rem;
  border: 1px solid #e0e7f0; border-radius: 10px; overflow: hidden;
}
:deep(.format-req-list li) {
  display: flex; align-items: baseline; gap: 0.6rem;
  padding: 0.78rem 1.4rem; font-size: 0.97rem; color: #343a40;
  border-bottom: 1px solid #edf0f5; line-height: 1.5;
}
:deep(.format-req-list li:last-child) { border-bottom: none; }
:deep(.format-req-list li:nth-child(even)) { background: #f8f9fc; }
:deep(.format-req-list li::before) {
  content: ""; display: inline-block; flex-shrink: 0;
  width: 7px; height: 7px; border-radius: 50%;
  background: var(--color-primary); margin-top: 5px;
}
:deep(.format-req-list li b) { color: var(--color-primary); font-weight: 700; white-space: nowrap; }

:deep(.req-info-box) {
  background: #e8f4fd; border-left: 4px solid var(--color-link);
  border-radius: 0 8px 8px 0; padding: 0.85rem 1.2rem;
  font-size: 0.88rem; color: #155a7d; margin-bottom: 2rem; font-weight: 500;
}
:deep(.template-dl-link) {
  color: var(--color-primary); font-weight: 700; text-decoration: underline;
  text-underline-offset: 3px; transition: color 0.2s;
}
:deep(.template-dl-link:hover) { color: var(--color-accent-dark); }

:deep(.submit-cta-box) {
  text-align: center; padding: 2rem 1.5rem;
  background: linear-gradient(135deg, #f0f4ff 0%, #e9ecef 100%);
  border-radius: 12px; border: 1px solid #d0d9e8;
}
:deep(.submit-cta-btn) {
  display: inline-block; background: var(--color-primary); color: #fff !important;
  padding: 14px 42px; border-radius: 6px; font-size: 1rem; font-weight: 600;
  text-decoration: none !important; letter-spacing: 0.04em;
  border: 2px solid var(--color-primary); transition: all 0.25s ease;
  box-shadow: 0 4px 14px rgba(0,51,102,0.28);
}
:deep(.submit-cta-btn:hover) {
  background: #fff; color: var(--color-primary) !important;
  box-shadow: 0 6px 20px rgba(0,51,102,0.15); transform: translateY(-2px);
}
:deep(.submit-footnote) { font-size: 0.82rem; color: #999; margin-top: 1rem; margin-bottom: 0; }

/* ── Registration Fee Section ── */
:deep(.registration-fee-section) { font-weight: 400; }

:deep(.fee-table-wrapper) { overflow-x: auto; margin: 1.5rem 0 2.25rem; border-radius: 12px; box-shadow: 0 4px 18px rgba(0,0,0,0.08); }
:deep(.fee-table) { width: 100%; border-collapse: collapse; }
:deep(.fee-table thead tr) { background: var(--color-primary); color: #fff; }
:deep(.fee-th-cat) {
  padding: 1rem 1.5rem; text-align: left;
  font-size: 0.9rem; font-weight: 700; letter-spacing: 0.04em; width: 40%;
}
:deep(.fee-th-price) {
  padding: 1rem 1.25rem; text-align: center;
  font-size: 0.9rem; font-weight: 700; letter-spacing: 0.04em;
}
:deep(.fee-th-sub) { font-size: 0.75rem; font-weight: 400; opacity: 0.85; }
:deep(.fee-table tbody tr) { border-bottom: 1px solid #e9ecef; transition: background 0.18s; }
:deep(.fee-table tbody tr:last-child) { border-bottom: none; }
:deep(.fee-table tbody tr:hover) { background: #eef3ff !important; }
:deep(.fee-tr-alt) { background: #f8f9fa; }
:deep(.fee-td-cat) { padding: 1.1rem 1.5rem; font-size: 1rem; color: #343a40; font-weight: 500; }
:deep(.fee-td-early) { padding: 1.1rem 1.25rem; text-align: center; font-size: 1.2rem; font-weight: 800; color: #1a6b2f; }
:deep(.fee-td-regular) { padding: 1.1rem 1.25rem; text-align: center; font-size: 1.05rem; font-weight: 700; color: #6c757d; }

:deep(.payment-methods-row) { display: flex; gap: 1.1rem; margin-bottom: 1.5rem; flex-wrap: wrap; }
:deep(.payment-method-card) {
  flex: 1; min-width: 270px;
  background: #f8f9fa; border-radius: 10px; border: 1px solid #e9ecef;
  padding: 1.4rem;
}
:deep(.payment-method-header) {
  font-size: 0.95rem; font-weight: 700; color: var(--color-primary);
  padding-bottom: 0.7rem; border-bottom: 2px solid #dee2e6; margin-bottom: 1rem;
}
:deep(.payment-detail-list) { list-style: none; padding: 0; margin: 0; font-size: 0.88rem; color: #495057; }
:deep(.payment-detail-list li) { padding: 0.38rem 0; border-bottom: 1px solid #e9ecef; }
:deep(.payment-detail-list li:last-child) { border-bottom: none; }
:deep(.detail-label) { font-weight: 600; color: #343a40; }
:deep(.payment-note-inline) { font-size: 0.82rem; color: #6c757d; margin-top: 0.75rem; margin-bottom: 0; }

:deep(.fee-includes-box) {
  background: #eaf7ec; border-left: 4px solid #28a745;
  border-radius: 0 8px 8px 0; padding: 0.95rem 1.25rem;
  font-size: 0.9rem; color: #1e5128; font-weight: 500;
}
:deep(.fee-includes-box i) { color: #28a745; }

@media (max-width: 768px) {
  .speakers-2026 .spk-grid { grid-template-columns: 1fr; }
  .speakers-2026 .spk-card--plenary { flex-direction: column; gap: 0.75rem; }

  .accordion-content-inner {
    padding: 16px;
  }

  :deep(.speakers-subtitle) {
    font-size: 1.3rem;
  }

  .qr-code-large {
    max-width: 150px;
  }

  .speaker-table td:first-child,
  .speaker-table th:first-child {
    width: auto;
  }

  :deep(.payment-method-card) {
    min-width: 100%;
  }

  /* Registration & Contact / Online Participation / Venue sections */
  .registration-section .fs-2 {
    font-size: 1.4rem !important;
  }

  .registration-section .p-5 {
    padding: 2rem !important;
  }

  .venue-icon-wrapper {
    font-size: 1.2rem !important;
  }

  .host-list a,
  .host-list span {
    font-size: var(--fs-body);
  }

  .logo-container {
    width: 34px;
    height: 34px;
  }

  .map-card .card-header {
    font-size: 0.9rem;
    padding: 0.5rem 0.75rem;
  }
}

@media (max-width: 576px) {
  /* 接駁車：日期＋時間一行、路線另起一行，避免路線欄被擠成一字一行 */
  .agenda-shuttle-table, .agenda-shuttle-table tbody, .agenda-shuttle-table tr { display: block; }
  .agenda-shuttle-table tr { margin-bottom: 0.6rem; }
  .agenda-shuttle-table td { display: inline; padding: 0 0.75rem 0 0; }
  .agenda-shuttle-table td:last-child { display: block; padding: 0; }

  .registration-section .fs-2 {
    font-size: 1.2rem !important;
  }

  .registration-section .p-5 {
    padding: 1.25rem !important;
  }

  .qr-code-large {
    max-width: 120px;
  }

  .host-list a,
  .host-list span {
    font-size: var(--fs-body);
  }

  .logo-container {
    width: 26px;
    height: 26px;
  }

  .map-card .card-header {
    font-size: 0.75rem;
    padding: 0.4rem 0.5rem;
  }

  :deep(.accordion-content-inner .agenda-table) {
    font-size: 0.85rem;
  }

  :deep(.accordion-content-inner .agenda-table .agenda-topics) {
    width: 100%;
  }
}
</style>