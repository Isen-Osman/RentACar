<script setup>
import { computed, ref } from 'vue'

const location = ref('')
const pickupDate = ref('')
const returnDate = ref('')
const searched = ref(false)
const activeCategory = ref('Сите')
const sortOrder = ref('recommended')
const categories = ['Сите', 'Економични', 'SUV', 'Луксузни']

const cars = [
  { name: 'Volkswagen Golf 8', type: 'Компакт', category: 'Економични', year: 2023, seats: 5, transmission: 'Автоматик', fuel: 'Дизел', price: 35, image: 'https://images.unsplash.com/photo-1616422285623-13ff0162193c?auto=format&fit=crop&w=900&q=85', badge: 'Популарно' },
  { name: 'BMW X3', type: 'SUV', category: 'SUV', year: 2023, seats: 5, transmission: 'Автоматик', fuel: 'Дизел', price: 68, image: 'https://images.unsplash.com/photo-1555215695-3004980ad54e?auto=format&fit=crop&w=900&q=85', badge: 'Премиум' },
  { name: 'Toyota Corolla', type: 'Седан', category: 'Економични', year: 2024, seats: 5, transmission: 'Автоматик', fuel: 'Хибрид', price: 42, image: 'https://images.unsplash.com/photo-1621007947382-bb3c3994e3fb?auto=format&fit=crop&w=900&q=85', badge: 'Хибрид' },
  { name: 'Mercedes-Benz C-Class', type: 'Луксузен седан', category: 'Луксузни', year: 2023, seats: 5, transmission: 'Автоматик', fuel: 'Дизел', price: 85, image: 'https://images.unsplash.com/photo-1618843479313-40f8afb4b4d8?auto=format&fit=crop&w=900&q=85', badge: 'Премиум' },
  { name: 'Škoda Kodiaq', type: 'SUV', category: 'SUV', year: 2024, seats: 7, transmission: 'Автоматик', fuel: 'Дизел', price: 72, image: 'https://images.unsplash.com/photo-1519641471654-76ce0107ad1b?auto=format&fit=crop&w=900&q=85', badge: '7 седишта' },
  { name: 'Peugeot 208', type: 'Градски', category: 'Економични', year: 2023, seats: 5, transmission: 'Мануелен', fuel: 'Бензин', price: 29, image: 'https://images.unsplash.com/photo-1609521263047-f8f205293f24?auto=format&fit=crop&w=900&q=85', badge: 'Одлична цена' },
]

const filteredCars = computed(() => {
  const categoryCars = activeCategory.value === 'Сите' ? cars : cars.filter((car) => car.category === activeCategory.value)
  if (sortOrder.value === 'price-ascending') return [...categoryCars].sort((a, b) => a.price - b.price)
  if (sortOrder.value === 'price-descending') return [...categoryCars].sort((a, b) => b.price - a.price)
  return categoryCars
})
const dateToday = new Date().toISOString().slice(0, 10)

function toggleFavorite(carName) {
  favorites.value = favorites.value.includes(carName)
    ? favorites.value.filter((name) => name !== carName)
    : [...favorites.value, carName]
  localStorage.setItem('rentway-favorites', JSON.stringify(favorites.value))
}

function searchCars() {
  searched.value = true
  document.querySelector('#cars')?.scrollIntoView({ behavior: 'smooth' })
}

function reserve(car) {
  selectedCar.value = car
  bookingPickup.value = pickupDate.value || dateToday
  const nextDay = new Date(`${bookingPickup.value}T00:00:00`)
  nextDay.setDate(nextDay.getDate() + 1)
  bookingReturn.value = returnDate.value || nextDay.toISOString().slice(0, 10)
}

function submitBooking() {
  const total = selectedCar.value.price * bookingDays.value
  const body = `Здраво, сакам да побарам резервација.\nАвтомобил: ${selectedCar.value.name}\nИме: ${bookingName.value}\nТелефон: ${bookingPhone.value}\nПреземање: ${bookingPickup.value}\nВраќање: ${bookingReturn.value}\nПроценета цена: €${total}`
  window.location.href = `mailto:info@rentacar.mk?subject=${encodeURIComponent('Барање за резервација')}&body=${encodeURIComponent(body)}`
}
</script>

<template>
  <div class="site-shell">
    <div class="topline"><div class="container top-inner"><span>Вашето патување започнува тука</span><div class="top-contact"><a href="tel:+38970123456">☎ &nbsp;+389 70 123 456</a><span class="top-divider"></span><span>MK &nbsp;⌄</span></div></div></div>
    <header class="container nav">
      <a class="brand" href="#home" aria-label="RentWay почетна"><span class="brand-mark">R</span><span>rent<span class="brand-green">way</span><small>MOVE YOUR WAY</small></span></a>
      <nav aria-label="Главна навигација"><a class="nav-active" href="#home">Почетна</a><a href="#cars">Автомобили</a><a href="#about">За нас</a><a href="#contact">Контакт</a></nav>
      <a class="nav-cta" href="#cars">Резервирај <span>↗</span></a>
    </header>

    <main id="home">
      <section class="hero">
        <div class="hero-image"></div><div class="hero-shade"></div>
        <div class="container hero-content">
          <div class="eyebrow"><span></span> СЛОБОДА НА СЕКОЈА РУТА</div>
          <h1>Патувај <em>слободно.</em><br>Изнајми паметно.</h1>
          <p>Пронајди го совршениот автомобил за твоето следно патување. Едноставно, сигурно и без скриени трошоци.</p>
          <div class="hero-points"><span><b>✓</b> Неограничени километри</span><span><b>✓</b> Бесплатно откажување</span></div>
        </div>
        <div class="container search-wrap">
          <form class="search-panel" @submit.prevent="searchCars">
            <label class="search-field location-field"><span class="field-icon">⌖</span><span class="field-content"><span class="field-label">ПРЕЗЕМАЊЕ</span><input v-model="location" placeholder="Град или аеродром" aria-label="Локација за преземање"></span></label>
            <label class="search-field"><span class="field-icon">▦</span><span class="field-content"><span class="field-label">ДАТУМ НА ПРЕЗЕМАЊЕ</span><input v-model="pickupDate" type="date" :min="dateToday" aria-label="Датум на преземање"></span></label>
            <label class="search-field"><span class="field-icon">▦</span><span class="field-content"><span class="field-label">ДАТУМ НА ВРАЌАЊЕ</span><input v-model="returnDate" type="date" :min="pickupDate || dateToday" aria-label="Датум на враќање"></span></label>
            <button class="search-button" type="submit">Пребарај автомобили <span>→</span></button>
          </form>
          <p v-if="searched" class="search-feedback">{{ location ? `Автомобили достапни во ${location}` : 'Избери автомобил и контактирај нè за достапност.' }}</p>
        </div>
      </section>

      <section class="trust-strip"><div class="container trust-inner"><span><b class="trust-icon">✦</b><span><strong>Проверени автомобили</strong><small>Сервисирани и подготвени</small></span></span><span><b class="trust-icon">◎</b><span><strong>Без скриени трошоци</strong><small>Цената што ја гледаш е цената што ја плаќаш</small></span></span><span><b class="trust-icon">♧</b><span><strong>Поддршка 24/7</strong><small>Тука сме кога ти требаме</small></span></span><span class="rating"><b>★★★★★</b><span><strong>4.9 / 5</strong><small>Од 500+ задоволни клиенти</small></span></span></div></section>

      <section id="cars" class="cars-section container">
        <div class="section-heading"><div><div class="eyebrow dark-eyebrow"><span></span> ИЗБЕРИ ГО СВОЕТО ВОЗИЛО</div><h2>Автомобили за <em>секое патување</em></h2><p>Од градски возења до викенд авантури — имаме автомобил за тебе.</p></div><a class="all-cars" href="#contact">Види ги сите автомобили <span>→</span></a></div>
        <div class="category-tabs" role="tablist" aria-label="Категорија на автомобил"><button v-for="category in categories" :key="category" :class="{ selected: activeCategory === category }" type="button" @click="activeCategory = category">{{ category }}</button></div>
        <label class="sort-control">Подреди по <select v-model="sortOrder" aria-label="Подреди автомобили"><option value="recommended">Препорачани</option><option value="price-ascending">Цена: најниска прво</option><option value="price-descending">Цена: највисока прво</option></select></label>
        <div v-if="filteredCars.length" class="car-grid">
          <article v-for="car in filteredCars" :key="car.name" class="car-card">
            <div class="car-image"><img :src="car.image" :alt="car.name" loading="lazy"><span class="car-badge">{{ car.badge }}</span><button class="favorite" :class="{ 'is-favorite': favorites.includes(car.name) }" type="button" :aria-pressed="favorites.includes(car.name)" :aria-label="favorites.includes(car.name) ? `Отстрани ${car.name} од омилени` : `Додај ${car.name} во омилени`" @click="toggleFavorite(car.name)">{{ favorites.includes(car.name) ? '♥' : '♡' }}</button></div>
            <div class="car-info"><div class="car-title"><div><span>{{ car.type }} · {{ car.year }}</span><h3>{{ car.name }}</h3></div><div class="car-rating">★ <b>4.9</b></div></div><div class="car-specs"><span>♙ {{ car.seats }} седишта</span><span>⚙ {{ car.transmission }}</span><span>⛽ {{ car.fuel }}</span></div><div class="car-bottom"><div class="price"><strong>€{{ car.price }}</strong><span> / ден</span></div><button class="book-button" type="button" @click="reserve(car)">Резервирај <span>↗</span></button></div></div>
          </article>
        </div>
        <div v-else class="empty-state">Нема автомобили во оваа категорија.</div>
      </section>

      <section id="about" class="bottom-cta"><div class="container cta-inner"><div><span class="eyebrow"><span></span> ТВОЕТО СЛЕДНО ПАТУВАЊЕ</span><h2>Подготвен/а си за <em>тргнување?</em></h2><p>Избери автомобил и ние ќе се погрижиме за останатото.</p></div><a href="#cars">Најди автомобил <span>→</span></a></div></section>
    </main>
    <div v-if="selectedCar" class="modal-backdrop" @click.self="selectedCar = null" @keydown.esc="selectedCar = null">
      <section class="booking-modal" role="dialog" aria-modal="true" :aria-labelledby="'booking-title'">
        <button class="modal-close" type="button" aria-label="Затвори" @click="selectedCar = null">×</button>
        <span class="eyebrow dark-eyebrow"><span></span> БАРАЊЕ ЗА РЕЗЕРВАЦИЈА</span>
        <h2 id="booking-title">{{ selectedCar.name }}</h2>
        <p class="modal-subtitle">Пополнете ги податоците за да испратите барање. Резервацијата се потврдува по контакт.</p>
        <form class="booking-form" @submit.prevent="submitBooking">
          <label>Име и презиме<input v-model="bookingName" required autocomplete="name" placeholder="Вашето име"></label>
          <label>Телефон<input v-model="bookingPhone" required type="tel" autocomplete="tel" placeholder="+389 7X XXX XXX"></label>
          <div class="booking-dates"><label>Преземање<input v-model="bookingPickup" required type="date" :min="dateToday"></label><label>Враќање<input v-model="bookingReturn" required type="date" :min="bookingPickup || dateToday"></label></div>
          <div class="booking-total"><span>{{ bookingDays }} {{ bookingDays === 1 ? 'ден' : 'дена' }} × €{{ selectedCar.price }} / ден</span><strong>€{{ selectedCar.price * bookingDays }}</strong></div>
          <button class="search-button" type="submit">Испрати барање <span>→</span></button>
        </form>
      </section>
    </div>
    <footer id="contact"><div class="container footer-inner"><a class="brand footer-brand" href="#home"><span class="brand-mark">R</span><span>rent<span class="brand-green">way</span><small>MOVE YOUR WAY</small></span></a><span>© 2025 RentWay. Сите права се задржани.</span><a href="mailto:info@rentacar.mk">info@rentacar.mk</a></div></footer>
  </div>
</template>

<style>
.sort-control{display:flex;align-items:center;justify-content:flex-end;gap:9px;margin:-53px 0 19px;font-size:10px;color:#78847c}.sort-control select{border:1px solid #e6ebe7;border-radius:6px;background:#fff;padding:8px 27px 8px 10px;color:#344239;font:600 10px 'DM Sans';cursor:pointer}.category-tabs{padding-right:180px}
@media(max-width:560px){.sort-control{margin:0 0 16px;justify-content:flex-start}.category-tabs{padding-right:0}}
</style>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Manrope:wght@400;500;600;700;800&display=swap');
:root{font-family:'DM Sans',sans-serif;color:#17211d;background:#fff;font-synthesis:none;text-rendering:optimizeLegibility;font-smooth:always;font-weight:400}*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;min-width:360px}.container{width:min(1160px,calc(100% - 64px));margin-inline:auto}.topline{height:36px;background:#17211d;color:#dbe2dd;font-size:11px}.top-inner,.top-contact{height:100%;display:flex;align-items:center;justify-content:space-between}.top-contact{gap:18px}.top-contact a{color:#dbe2dd;text-decoration:none}.top-divider{height:14px;width:1px;background:#48534d}.nav{height:78px;display:flex;align-items:center;justify-content:space-between}.brand{display:flex;align-items:center;gap:9px;color:#17211d;text-decoration:none;font:800 23px Manrope,sans-serif;letter-spacing:-1.2px}.brand-mark{width:36px;height:36px;background:#9ad13a;color:#17211d;border-radius:11px;display:grid;place-items:center;font:800 21px Manrope;transform:skew(-5deg)}.brand-green{color:#83b72a}.brand small{display:block;font:700 8px 'DM Sans';letter-spacing:2px;color:#718077;margin-top:-2px}.nav nav{display:flex;gap:35px}.nav nav a{text-decoration:none;color:#65716a;font-size:13px;font-weight:600}.nav nav a:hover,.nav nav .nav-active{color:#17211d}.nav-cta,.bottom-cta a{background:#17211d;color:white;text-decoration:none;border-radius:7px;padding:13px 19px;font-size:12px;font-weight:700}.nav-cta span,.bottom-cta a span{color:#a5d750;margin-left:13px}.hero{height:526px;position:relative;color:white;background:#15211b}.hero-image{position:absolute;inset:0;background-image:url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=2000&q=90');background-size:cover;background-position:center 56%;opacity:.79}.hero-shade{position:absolute;inset:0;background:linear-gradient(90deg,rgba(12,22,18,.95) 0%,rgba(15,25,20,.77) 43%,rgba(15,25,20,.08) 100%),linear-gradient(0deg,rgba(13,23,18,.4),transparent 60%)}.hero-content{position:relative;padding-top:77px}.eyebrow{font-size:10px;font-weight:700;letter-spacing:1.7px;color:#e5ecdf;display:flex;align-items:center;gap:9px}.eyebrow>span{width:7px;height:7px;border-radius:50%;background:#9bd23c;display:inline-block}.hero h1,.section-heading h2,.bottom-cta h2{font:800 51px/1.13 Manrope,sans-serif;letter-spacing:-2.6px;margin:19px 0 13px}.hero h1 em,.section-heading h2 em,.bottom-cta h2 em{color:#a4d84e;font-style:normal}.hero-content>p{font-size:14px;line-height:1.75;color:#d1dad3;max-width:470px;margin:0}.hero-points{display:flex;gap:24px;margin-top:22px;font-size:11px;color:#e7ece8}.hero-points b{color:#a8d94e;font-size:15px;margin-right:5px}.search-wrap{position:absolute;bottom:-40px;left:50%;transform:translateX(-50%);z-index:2}.search-panel{min-height:82px;background:#fff;border-radius:10px;box-shadow:0 12px 40px #14251c24;display:grid;grid-template-columns:1.15fr 1fr 1fr auto;align-items:center;padding:12px 14px;color:#17211d}.search-field{display:flex;align-items:center;gap:12px;padding:7px 19px;border-right:1px solid #e9ecea;min-width:0}.field-icon{color:#8dbd37;font-size:22px}.field-content{display:flex;flex-direction:column;min-width:0;gap:5px}.field-label{font-weight:700;letter-spacing:.7px;font-size:9px;color:#707d75}.search-field input{border:0;outline:0;padding:0;background:transparent;font:500 12px 'DM Sans';color:#28332c;min-width:0;width:100%}.search-field input::placeholder{color:#25312a;opacity:1}.search-button{border:0;border-radius:7px;background:#9bd23c;color:#17211d;font:700 12px 'DM Sans';padding:16px 18px;cursor:pointer;white-space:nowrap}.search-button span{margin-left:17px;font-size:16px}.search-feedback{position:absolute;background:#fff;color:#39483e;box-shadow:0 5px 20px #0002;border-radius:0 0 8px 8px;padding:10px 18px;font-size:12px;margin:0 15px}.trust-strip{margin-top:40px;background:#f7f9f6;border-bottom:1px solid #eef1ee}.trust-inner{height:97px;display:flex;align-items:center;justify-content:space-between}.trust-inner>span{display:flex;align-items:center;gap:12px}.trust-inner strong{display:block;font-size:11px;color:#28342d}.trust-inner small{display:block;font-size:9px;color:#7d8981;margin-top:5px}.trust-icon{width:36px;height:36px;display:grid;place-items:center;border-radius:50%;background:#edf4e4;color:#73a925;font-size:18px}.rating>b{font-size:12px;letter-spacing:2px;color:#e8aa36}.cars-section{padding-top:74px;padding-bottom:78px}.section-heading{display:flex;align-items:flex-end;justify-content:space-between}.dark-eyebrow{color:#728075;font-size:9px}.section-heading h2,.bottom-cta h2{font-size:31px;letter-spacing:-1.3px;margin:13px 0 7px}.section-heading h2 em{color:#79a934}.section-heading p,.bottom-cta p{font-size:12px;color:#7a867f;margin:0}.all-cars{font-size:11px;text-decoration:none;color:#28342d;font-weight:700;padding-bottom:7px}.all-cars span{color:#7ba934;margin-left:8px}.category-tabs{display:flex;gap:8px;margin-top:28px;margin-bottom:19px}.category-tabs button{border:1px solid #e6ebe7;background:white;border-radius:20px;padding:9px 17px;font:600 10px 'DM Sans';color:#69766e;cursor:pointer}.category-tabs button.selected{background:#17211d;color:white;border-color:#17211d}.car-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:19px}.car-card{border:1px solid #e9edea;border-radius:10px;overflow:hidden;background:white;transition:transform .2s,box-shadow .2s}.car-card:hover{transform:translateY(-3px);box-shadow:0 14px 32px #17211d12}.car-image{position:relative;height:174px;background:#e5e9e6}.car-image img{width:100%;height:100%;object-fit:cover}.car-badge{position:absolute;left:12px;top:12px;background:#fff;border-radius:4px;padding:6px 9px;font-size:9px;font-weight:700;color:#44533f}.favorite{position:absolute;right:12px;top:10px;width:30px;height:30px;border:0;border-radius:50%;background:#fff;color:#5c665f;font-size:18px;cursor:pointer}.car-info{padding:15px 15px 13px}.car-title{display:flex;justify-content:space-between;align-items:flex-start}.car-title>div:first-child>span{font-size:9px;color:#89948d}.car-title h3{font:700 15px Manrope,sans-serif;margin:4px 0 0;letter-spacing:-.3px}.car-rating{font-size:11px;color:#e1a832}.car-rating b{color:#536056;font-size:10px}.car-specs{display:flex;justify-content:space-between;border-bottom:1px solid #edf0ed;padding:14px 0 12px;color:#718078;font-size:9px}.car-bottom{display:flex;align-items:center;justify-content:space-between;padding-top:12px}.price strong{font:800 20px Manrope;color:#1a261f}.price span{font-size:10px;color:#849087}.book-button{background:#f0f5e9;border:0;border-radius:5px;padding:10px 12px;color:#314526;font:700 10px 'DM Sans';cursor:pointer}.book-button span{margin-left:8px}.empty-state{padding:45px;text-align:center;color:#7d8981;background:#f7f9f6;border-radius:9px}.bottom-cta{background:#17211d;color:white;padding:39px 0}.cta-inner{display:flex;align-items:center;justify-content:space-between}.bottom-cta .eyebrow{font-size:9px}.bottom-cta h2{font-size:27px;margin:10px 0 5px}.bottom-cta p{color:#aeb9b1}.bottom-cta a{background:#9bd23c;color:#17211d}.bottom-cta a span{color:#17211d}footer{background:#111a15;color:#89958d}.footer-inner{height:78px;display:flex;align-items:center;justify-content:space-between;font-size:10px}.footer-brand{color:white;font-size:20px}.footer-brand .brand-mark{width:31px;height:31px;font-size:17px}
@media(max-width:800px){.container{width:calc(100% - 40px)}.nav{height:70px}.nav nav{gap:15px}.nav nav a{font-size:11px}.hero{height:555px}.hero-content{padding-top:73px}.hero h1{font-size:43px}.search-wrap{bottom:-103px}.search-panel{grid-template-columns:1fr 1fr;padding:10px}.search-field{padding:10px;border-bottom:1px solid #e9ecea}.search-field:nth-child(2){border-right:0}.search-field:nth-child(3){border-bottom:0}.search-button{margin:6px}.trust-strip{margin-top:103px}.trust-inner{height:auto;min-height:110px;display:grid;grid-template-columns:1fr 1fr;gap:16px;padding-block:19px}.car-grid{grid-template-columns:repeat(2,1fr)}.section-heading h2{font-size:27px}}
@media(max-width:560px){body{min-width:320px}.container{width:calc(100% - 32px)}.topline{font-size:9px}.top-contact{gap:9px}.nav{height:65px}.brand{font-size:19px}.brand-mark{width:31px;height:31px}.nav nav{display:none}.nav-cta{font-size:10px;padding:11px 13px}.hero{height:575px}.hero-image{background-position:60% center}.hero-shade{background:linear-gradient(90deg,rgba(12,22,18,.94),rgba(15,25,20,.54)),linear-gradient(0deg,rgba(13,23,18,.45),transparent)}.hero-content{padding-top:67px}.hero h1{font-size:39px;letter-spacing:-1.9px}.hero-content>p{font-size:13px;max-width:360px}.hero-points{gap:11px;flex-wrap:wrap;font-size:9px}.search-wrap{bottom:-119px}.search-panel{grid-template-columns:1fr 1fr;padding:8px}.search-field{gap:8px;padding:10px 8px}.field-icon{font-size:17px}.field-label{font-size:7px}.search-field input{font-size:10px}.search-button{grid-column:1/-1;padding:13px}.trust-strip{margin-top:119px}.trust-inner{gap:16px 8px}.trust-inner>span{gap:8px}.trust-icon{width:30px;height:30px;font-size:15px}.trust-inner strong{font-size:9px}.trust-inner small{font-size:8px;line-height:1.35}.cars-section{padding-top:53px;padding-bottom:50px}.section-heading{align-items:flex-start;gap:12px}.section-heading h2{font-size:24px}.section-heading p{font-size:10px;line-height:1.5}.all-cars{white-space:nowrap;font-size:9px;margin-top:18px}.category-tabs{gap:6px;overflow:auto;padding-bottom:3px}.category-tabs button{white-space:nowrap;padding:8px 12px;font-size:9px}.car-grid{grid-template-columns:1fr;gap:13px}.car-image{height:190px}.car-specs{font-size:9px}.cta-inner{align-items:flex-start;gap:18px;flex-direction:column}.bottom-cta h2{font-size:24px}.footer-inner{height:auto;min-height:100px;flex-wrap:wrap;gap:12px;padding-block:18px}.footer-inner>span{order:3;width:100%}}
</style>
