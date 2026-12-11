<script setup lang="ts">
import { RouterLink } from 'vue-router'
import Pill from '@/components/Pill.vue'
import '@/components/cases/mindset/board.css'
import './staylo.css'

/**
 * Кейс Staylo: от выбора жилья к бронированию без неожиданных расходов.
 * Вёрстка — та же доска, что у Mindset (классы mb- из board.css), свои блоки — с префиксом st-.
 * Интерфейсы в схемах свёрстаны кодом и условны: это не оригинальные экраны Staylo
 */

const nav = [
  { id: 'overview', label: 'о проекте' },
  { id: 'discovery', label: 'discovery' },
  { id: 'jtbd', label: 'JTBD' },
  { id: 'strategy', label: 'стратегия' },
  { id: 'flow', label: 'сценарии' },
  { id: 'solution', label: 'решения' },
  { id: 'results', label: 'результаты' },
]

const kpis = [
  { value: '+29,3%', label: 'Конверсия из карточки в бронь', note: 'с 4,1% до 5,3%', key: true },
  { value: '−22%', label: 'Отказы на чекауте', note: 'относительное снижение' },
  { value: '−30%', label: 'Обращения в поддержку', note: 'по условиям бронирования' },
  { value: '4 → 2', label: 'Шаги чекаута', note: 'сокращение на 50%' },
]

const methods = [
  { m: 'UX-аудит', g: 'Выявить проблемы интерфейса и взаимодействия' },
  { m: 'Анализ продуктовых метрик', g: 'Определить проблемные этапы воронки' },
  { m: 'Анализ обращений в поддержку', g: 'Выявить повторяющиеся вопросы и причины затруднений' },
  { m: 'Анализ User Flow', g: 'Найти избыточные действия и точки возникновения ошибок' },
  { m: 'Эвристический анализ', g: 'Оценить понятность интерфейса, навигацию и обратную связь' },
]

const insights = [
  {
    title: 'Непрозрачная стоимость',
    text: 'Пользователь не всегда понимал, сколько нужно заплатить за проживание и как в сумму включены дополнительные платежи',
  },
  {
    title: 'Неочевидные условия аренды',
    text: 'Информация о депозите и отмене бронирования была недостаточно заметной и понятной',
  },
  {
    title: 'Избыточный сценарий оформления',
    text: 'Четыре шага подряд добавляли действий уже после того, как пользователь решил бронировать',
  },
  {
    title: 'Слабая визуальная иерархия',
    text: 'Ключевая информация конкурировала со второстепенной и мешала принять решение',
  },
]

const chain = [
  'Непрозрачная стоимость и условия аренды',
  'Неуверенность в решении',
  'Дополнительные действия и вопросы',
]

const bizProblems = [
  'Потеря бронирований на этапе решения и оформления',
  'Дополнительная нагрузка на службу поддержки',
  'Риск потерять доверие из-за непрозрачной стоимости',
]

const jobs = [
  {
    kicker: 'JTBD №1 — Принятие решения',
    when: 'Когда я выбираю жильё для поездки,',
    want: 'я хочу заранее понимать полную стоимость проживания, размер депозита и условия отмены,',
    so: 'чтобы принять взвешенное решение и избежать неожиданных расходов',
  },
  {
    kicker: 'JTBD №2 — Завершение бронирования',
    when: 'Когда я уже выбрал подходящее жильё,',
    want: 'я хочу быстро оформить и оплатить бронирование,',
    so: 'чтобы подтвердить проживание без лишних действий и риска ошибиться',
  },
]

const directions = [
  {
    title: 'Прозрачность до принятия решения',
    text: 'Перенести важную информацию о стоимости и условиях аренды на этап выбора жилья',
  },
  {
    title: 'Минимум действий после решения',
    text: 'Сократить шаги, упростить заполнение данных и быстро перейти к оплате',
  },
]

const hypotheses = [
  { h: 'Полная стоимость в карточке объекта', e: 'Рост конверсии в бронирование' },
  { h: 'Выделить депозит и условия отмены', e: 'Меньше вопросов, больше доверия' },
  { h: 'Чекаут из двух шагов вместо четырёх', e: 'Меньше незавершённых бронирований' },
  { h: 'Быстрый способ оплаты', e: 'Оформление занимает меньше времени' },
  { h: 'Улучшить визуальную иерархию', e: 'Ниже когнитивная нагрузка' },
]

const options = [
  {
    status: 'Рассматривала',
    title: 'Точечно улучшить существующие экраны',
    minus: ['Не устраняет избыточность сценария'],
    pick: false,
  },
  {
    status: 'Рассматривала',
    title: 'Все действия на одном экране',
    minus: ['Риск перегрузить информацией и полями ввода'],
    pick: false,
  },
  {
    status: 'Выбрала',
    title: 'Двухшаговый чекаут',
    plus: ['Баланс скорости оформления и контроля', 'Ввод данных отделён от подтверждения', 'Не требует перестройки архитектуры'],
    pick: true,
  },
]

const process = [
  { t: 'User Flow', d: 'последовательность действий, переходы и точки решения' },
  { t: 'Wireframes', d: 'информационная архитектура и структура экранов' },
  { t: 'Согласование с PM', d: 'гипотезы и соответствие бизнес-требованиям' },
  { t: 'High-fidelity UI', d: 'интерфейсы, компоненты и состояния' },
  { t: 'Прототип', d: 'целостность сценария и подготовка к тестированию' },
]

const priceParts = ['Стоимость проживания', 'Обязательные дополнительные платежи', 'Итоговая стоимость бронирования', 'Депозит и условия его возврата']

const levels = [
  { p: 'Первичный', c: 'Итоговая стоимость, основное целевое действие' },
  { p: 'Вторичный', c: 'Даты, данные гостя, депозит, условия отмены' },
  { p: 'Третичный', c: 'Дополнительные пояснения и подробные правила' },
]

const tasks = [
  'Найти подходящий объект на заданные даты',
  'Определить итоговую стоимость и размер депозита',
  'Проверить условия отмены бронирования',
  'Пройти оформление до подтверждения оплаты',
]

const fixes = [
  { was: 'Депозит воспринимался как часть стоимости проживания', now: 'Визуально разделила платежи' },
  { was: 'Условия отмены требовали пояснений', now: 'Упростила формулировки' },
  { was: 'Неочевидно, что проверить перед оплатой', now: 'Усилила иерархию блока подтверждения' },
  { was: 'Неоднозначные подписи элементов', now: 'Уточнила микрокопирайтинг' },
]

const systemWins = [
  'Единообразие интерфейсов на всех этапах бронирования',
  'Меньше уникальных решений в разработке',
  'Сценарий масштабируется под новые способы оплаты и условия аренды',
  'Следующие продуктовые итерации проще',
]

const pipeline = ['Проблемы и гипотезы с PM', 'Ограничения с разработкой', 'Макеты и прототип', 'Тест в Maze', 'Доработки', 'Design QA', 'Вся аудитория']

const team = [
  {
    title: 'С Product Manager',
    text: 'Выбирали приоритетные проблемы и оценивали влияние решений на метрики: ценность для пользователя, эффект для бизнеса и трудозатраты',
  },
  {
    title: 'С разработкой',
    text: 'Обсуждали ограничения архитектуры бронирования, объединение шагов и быструю оплату, чтобы сократить объём изменений без потери ценности',
  },
  {
    title: 'Передача и Design QA',
    text: 'Макеты, прототип, состояния компонентов, логика валидации и спецификации. Проверка переходов, финансовой информации и ошибок',
  },
]

const next = [
  { title: 'Сохранённые данные гостя', text: 'Чтобы повторное бронирование было быстрее' },
  { title: 'Персональная выдача', text: 'Поиск с учётом предпочтений пользователя' },
  { title: 'Повторное бронирование', text: 'Выше Retention и короче путь до целевого действия' },
]
</script>

<template>
  <div class="mb">
    <!-- Обложка: заголовок, схема стоимости вместо телефона, ключевые факты -->
    <section class="mb-cover">
      <div class="mb-cv-left">
        <div class="flex flex-col items-start gap-5">
          <Pill :to="{ name: 'home', hash: '#projects' }" variant="light" medium class="mb-back">
            ← Все проекты
          </Pill>
          <div class="mb-cv-brand">Staylo</div>
        </div>
        <h1 class="mb-cv-h">От выбора жилья <span>к бронированию без неожиданных расходов</span></h1>
        <div class="mb-cv-foot">Сервис <b>бронирования жилья</b></div>
      </div>

      <div class="st-cv-card">
        <div class="st-ui" role="img" aria-label="Схема блока стоимости: проживание, сборы, итог, отдельно — возвратный депозит">
          <div class="st-row"><span>Проживание<small>5 ночей × 6 000 ₽</small></span><b>30 000 ₽</b></div>
          <div class="st-row"><span>Дополнительные сборы</span><b>2 000 ₽</b></div>
          <div class="st-row st-total"><span>Итого</span><b>32 000 ₽</b></div>
          <div class="st-dep">
            <div class="st-row"><span>Возвратный депозит</span><b>5 000 ₽</b></div>
            <small>Оплачивается отдельно и возвращается</small>
          </div>
          <span class="st-free">✓ Бесплатная отмена</span>
          <span class="st-btn">Забронировать</span>
        </div>
      </div>

      <div class="mb-cv-right">
        <div class="mb-cv-pair"><b>Роль</b><span class="mb-cv-m">UX/UI Designer</span></div>
        <b>Чекаут из 4 шагов<br />стал двухшаговым</b>
        <div class="mb-mark" aria-hidden="true">
          <i class="p1"></i><i class="c"></i><i class="c"></i><i class="p2"></i>
        </div>
        <div class="flex flex-col gap-1">
          <span class="mb-cv-m whitespace-nowrap">{4,1% → 5,3%}</span>
          <b>Конверсия из карточки в бронь</b>
        </div>
        <div class="mb-cv-pair">
          <b>Процесс</b><span class="mb-cv-m">Discovery, UX-аудит, JTBD, User Flow, UX/UI, тест в Maze, Design QA</span>
        </div>
      </div>
    </section>

    <!-- О проекте -->
    <section id="overview" class="mb-board violet mb-about">
      <nav class="mb-navpills" aria-label="Разделы кейса">
        <RouterLink v-for="(item, i) in nav" :key="item.id" :to="{ hash: '#' + item.id }" :class="{ on: i === 0 }">
          {{ item.label }}
        </RouterLink>
      </nav>
      <div class="mb-ab-l">
        <p class="mb-ab-lead">
          Staylo — сервис поиска и бронирования жилья для краткосрочного проживания. Я перепроектировала путь от
          карточки объекта до оплаты
        </p>
        <p>
          На платформе находят жильё, изучают условия аренды и бронируют онлайн. Аудитория — самостоятельные
          путешественники, пары и семьи, которые планируют поездки
        </p>
        <div class="mb-ab-meta">
          <div><span>Роль</span>UX/UI Designer</div>
          <div>
            <span>Что делала</span>Исследование сценария, UX-проблемы и гипотезы, новый сценарий бронирования, прототип,
            подготовка к разработке
          </div>
          <div><span>Цель</span>Повысить конверсию в бронирование, убрав барьеры между выбором жилья и оплатой</div>
        </div>
      </div>
      <div class="st-kpis">
        <div v-for="k in kpis" :key="k.label" :class="{ key: k.key }">
          <span>{{ k.label }}</span>
          <b class="mb-num">{{ k.value }}</b>
          <em>{{ k.note }}</em>
        </div>
      </div>
    </section>

    <!-- 01 Discovery -->
    <section id="discovery" class="mb-board">
      <div class="mb-bh">
        <div class="mb-bl"><span class="mb-bno">{01}</span><span class="mb-bey">Discovery</span></div>
        <h2>Что мешает <span>завершить бронирование</span></h2>
        <p>
          Сначала изучила текущий сценарий, чтобы найти интерфейсные и функциональные барьеры перед целевым
          действием
        </p>
      </div>

      <div class="st-table mb-ind">
        <div class="st-th"><span>Метод</span><span>Цель</span></div>
        <div v-for="row in methods" :key="row.m"><b>{{ row.m }}</b><span>{{ row.g }}</span></div>
      </div>

      <div class="mb-g2 mt-10">
        <div class="mb-tile">
          <span class="mb-kick">UX-аудит</span>
          <b class="mb-tt">Прошла сценарий сама и зафиксировала проблемы на скриншотах</b>
          <p>
            Оценивала визуальную иерархию, понятность формулировок, навигацию и обратную связь. Приоритет проблем —
            по влиянию на конверсию, частоте и сложности реализации
          </p>
        </div>
        <div class="mb-tile">
          <span class="mb-kick">Обращения в поддержку</span>
          <b class="mb-tt">Вопросы — индикатор того, чего не хватает в интерфейсе</b>
          <p>
            Сгруппировала обращения по темам. Повторялись вопросы о стоимости проживания, депозите, условиях отмены и
            оформлении
          </p>
        </div>
      </div>

      <h3 class="mb-sub">Ключевые инсайты</h3>
      <div class="mb-g2">
        <div v-for="(item, i) in insights" :key="item.title" class="mb-ins st-ins">
          <span class="n mb-num">{{ i + 1 }}</span>
          <b>{{ item.title }}</b>
          <p>{{ item.text }}</p>
        </div>
      </div>
      <div class="mb-hyp">
        <span class="mb-kick">Гипотеза</span>
        <p>
          Главный барьер — не только число шагов оформления, но и <em>неуверенность</em> пользователя перед
          финансовой операцией
        </p>
      </div>
    </section>

    <!-- 02 Продуктовая проблема -->
    <section id="problem" class="mb-board sky">
      <div class="mb-bh">
        <div class="mb-bl"><span class="mb-bno">{02}</span><span class="mb-bey">Продуктовая проблема</span></div>
        <h2>Два барьера подряд: <span>информационный и операционный</span></h2>
        <p>
          При выборе жилья сложно оценить итоговую стоимость и условия. А после решения ждёт многошаговое оформление
        </p>
      </div>

      <div class="mb-flow mb-ind st-chain" aria-label="Причинно-следственная связь">
        <template v-for="step in chain" :key="step">
          <span>{{ step }}</span>
          <i aria-hidden="true">→</i>
        </template>
        <span class="k">Отказ от бронирования</span>
        <i aria-hidden="true">или</i>
        <span class="k">Обращение в поддержку</span>
      </div>

      <div class="mb-pb mt-10">
        <div class="mb-quote">
          <span class="mb-kick">Проблема пользователя</span>
          Не получается быстро оценить финансовые обязательства и условия, а оформление требует лишних усилий
        </div>
        <div class="mb-biz">
          <span class="mb-kick">Проблема бизнеса</span>
          <b class="mb-huge mb-num">4,1%</b>
          <p>конверсия из карточки объекта в бронирование</p>
          <ul class="mb-dots st-biz">
            <li v-for="item in bizProblems" :key="item">{{ item }}</li>
          </ul>
        </div>
      </div>
      <div class="mb-task">
        <span class="mb-kick">Задача</span>
        <p>
          Не просто редизайн интерфейса, а устранение причин, по которым люди откладывали или прерывали бронирование
        </p>
      </div>
    </section>

    <!-- 03 JTBD -->
    <section id="jtbd" class="mb-board">
      <div class="mb-bh">
        <div class="mb-bl"><span class="mb-bno">{03}</span><span class="mb-bey">Jobs-to-be-Done</span></div>
        <h2>Две задачи: <span>решить и оформить</span></h2>
      </div>
      <div class="mb-g2">
        <div v-for="job in jobs" :key="job.kicker" class="mb-tile st-job">
          <span class="mb-kick">{{ job.kicker }}</span>
          <p class="mb-lg">
            {{ job.when }} <b>{{ job.want }}</b> {{ job.so }}
          </p>
        </div>
      </div>
      <div class="mb-crit">
        <b>Что это дало</b>
        Сценарий разделился на этап решения и этап оформления, у каждого — свои требования к интерфейсу
      </div>
    </section>

    <!-- 04 Стратегия -->
    <section id="strategy" class="mb-board dark">
      <div class="mb-bh">
        <div class="mb-bl"><span class="mb-bno">{04}</span><span class="mb-bey">Продуктовая стратегия</span></div>
        <h2>Всё важное — до решения, <span>минимум действий — после</span></h2>
      </div>
      <div class="mb-g2 mb-lines st-dirs">
        <div v-for="(item, i) in directions" :key="item.title">
          <i>0{{ i + 1 }}</i>
          <b>{{ item.title }}</b>
          <p>{{ item.text }}</p>
        </div>
      </div>

      <h3 class="mb-sub">Продуктовые гипотезы</h3>
      <div class="st-table mb-ind">
        <div class="st-th"><span>Гипотеза</span><span>Ожидаемый эффект</span></div>
        <div v-for="row in hypotheses" :key="row.h"><b>{{ row.h }}</b><span>{{ row.e }}</span></div>
      </div>

      <h3 class="mb-sub">Три варианта сценария</h3>
      <div class="mb-g3">
        <div v-for="opt in options" :key="opt.title" class="mb-opt" :class="{ pick: opt.pick }">
          <span class="st">{{ opt.status }}</span>
          <b>{{ opt.title }}</b>
          <ul>
            <li v-for="item in opt.plus" :key="item" class="p">{{ item }}</li>
            <li v-for="item in opt.minus" :key="item" class="m">{{ item }}</li>
          </ul>
        </div>
      </div>
      <div class="mb-howm">
        <span class="mb-kick">Почему два шага</span>
        Ввод данных и подтверждение логически разделены, а пользователь не перегружен информацией. Решение учитывало
        текущую техническую архитектуру и не требовало перестраивать бронирование целиком
      </div>
    </section>

    <!-- 05 Сценарии -->
    <section id="flow" class="mb-board">
      <div class="mb-bh">
        <div class="mb-bl"><span class="mb-bno">{05}</span><span class="mb-bey">Проектирование сценариев</span></div>
        <h2>Вдвое меньше шагов <span>после решения о брони</span></h2>
        <p>
          Зафиксировала текущий сценарий, нашла лишние переходы и спроектировала путь от выбора объекта до
          подтверждения оплаты
        </p>
      </div>

      <div class="st-asis mb-ind">
        <div>
          <span class="mb-kick">AS IS — было</span>
          <div class="mb-flow">
            <span>Карточка</span><i aria-hidden="true">→</i>
            <span>Шаг 1</span><i aria-hidden="true">→</i>
            <span>Шаг 2</span><i aria-hidden="true">→</i>
            <span>Шаг 3</span><i aria-hidden="true">→</i>
            <span>Шаг 4</span><i aria-hidden="true">→</i>
            <span>Бронь</span>
          </div>
        </div>
        <div>
          <span class="mb-kick">TO BE — стало</span>
          <div class="mb-flow">
            <span>Карточка с полной стоимостью</span><i aria-hidden="true">→</i>
            <span class="k">Данные бронирования</span><i aria-hidden="true">→</i>
            <span class="k">Подтверждение и оплата</span><i aria-hidden="true">→</i>
            <span>Бронь</span>
          </div>
        </div>
      </div>
      <div class="mb-eighty mb-ind">
        <b class="mb-num">−50%</b>
        <span>шагов оформления: главный принцип — меньше действий после того, как решение о брони уже принято</span>
      </div>

      <h3 class="mb-sub">Процесс проектирования</h3>
      <ol class="st-proc">
        <li v-for="(item, i) in process" :key="item.t">
          <i class="mb-num">{{ i + 1 }}</i>
          <b>{{ item.t }}</b>
          <span>{{ item.d }}</span>
        </li>
      </ol>
    </section>

    <!-- 06 Решения -->
    <section id="solution" class="mb-board sky">
      <div class="mb-bh">
        <div class="mb-bl"><span class="mb-bno">{06}</span><span class="mb-bey">UX/UI-решения</span></div>
        <h2>Прозрачная стоимость <span>и короткий чекаут</span></h2>
      </div>

      <!-- 6.1 Стоимость -->
      <div class="st-sol">
        <div class="st-sol-t">
          <span class="mb-sn">6.1 · Стоимость</span>
          <h4>Сумма разложена на понятные части</h4>
          <ul class="mb-dots">
            <li v-for="item in priceParts" :key="item">{{ item }}</li>
          </ul>
          <p>
            Отдельно — бронирование и возвратный депозит, чтобы их не принимали за один невозвратный платёж. Так
            финансовые обязательства видны до перехода к оплате
          </p>
        </div>
        <div class="st-sol-v">
          <div class="st-ui">
            <div class="st-row"><span>Стоимость проживания<small>5 ночей × 6 000 ₽</small></span><b>30 000 ₽</b></div>
            <div class="st-row"><span>Дополнительные сборы</span><b>2 000 ₽</b></div>
            <div class="st-row st-total"><span>Итого за бронирование</span><b>32 000 ₽</b></div>
            <div class="st-dep">
              <div class="st-row"><span>Возвратный депозит</span><b>5 000 ₽</b></div>
              <small>Оплачивается отдельно и возвращается при соблюдении условий проживания</small>
            </div>
            <div class="st-free-row">
              <span class="st-free">✓ Бесплатная отмена</span><small>До даты, указанной в условиях</small>
            </div>
            <span class="st-btn">Забронировать</span>
          </div>
          <small class="st-cap">Схема блока, не оригинальный интерфейс Staylo. Суммы условные</small>
        </div>
      </div>

      <!-- 6.3 Чекаут -->
      <div class="st-sol">
        <div class="st-sol-t">
          <span class="mb-sn">6.3 · Чекаут</span>
          <h4>Два логических шага вместо четырёх</h4>
          <p>
            На первом шаге человек вводит данные, на втором — проверяет их, видит итоговые условия и платит. Главные
            параметры брони перед оплатой остаются на виду, и процесс под контролем
          </p>
        </div>
        <div class="st-sol-v st-co">
          <div class="st-ui">
            <span class="st-step">Шаг 1 из 2</span>
            <b class="st-uih">Данные бронирования</b>
            <div class="st-sum"><b>Информация о проживании</b><small>Даты · Количество гостей</small></div>
            <span class="st-field">Имя и фамилия</span>
            <span class="st-field">Электронная почта</span>
            <span class="st-field">Номер телефона</span>
            <span class="st-btn">Продолжить</span>
          </div>
          <div class="st-ui">
            <span class="st-step">Шаг 2 из 2</span>
            <b class="st-uih">Подтверждение и оплата</b>
            <div class="st-sum"><b>Ваше бронирование</b><small>Объект · Даты · Гости</small></div>
            <div class="st-row st-total"><span>Итоговая стоимость</span><b>32 000 ₽</b></div>
            <span class="st-field st-pay">Способ оплаты</span>
            <span class="st-check">Согласие с условиями</span>
            <span class="st-btn">Оплатить</span>
          </div>
        </div>
      </div>

      <div class="mb-g3 mt-14">
        <div class="mb-tile">
          <span class="mb-sn">6.2 · Условия отмены</span>
          <b class="mb-tt">Отдельный блок и понятные формулировки</b>
          <p>
            Progressive Disclosure: главное видно сразу, подробные правила — по запросу. Баланс информативности и
            плотности интерфейса
          </p>
        </div>
        <div class="mb-tile">
          <span class="mb-sn">6.4 · Быстрая оплата</span>
          <b class="mb-tt">Меньше действий в конце воронки</b>
          <p>
            Во время проектирования нашла ещё одну точку оптимизации и инициировала быструю оплату как отдельную
            продуктовую гипотезу
          </p>
        </div>
        <div class="mb-tile">
          <span class="mb-sn">6.5 · Обратная связь</span>
          <b class="mb-tt">Предсказуемое состояние системы</b>
          <p>
            Валидация полей, загрузка, ошибки и подтверждение брони — чтобы не было повторных действий и случайного
            выхода из сценария
          </p>
        </div>
      </div>

      <h3 class="mb-sub">6.5 · Три уровня информации</h3>
      <div class="st-table mb-ind">
        <div class="st-th"><span>Приоритет</span><span>Содержание</span></div>
        <div v-for="row in levels" :key="row.p"><b>{{ row.p }}</b><span>{{ row.c }}</span></div>
      </div>

      <h3 class="mb-sub">6.6 · UX-тестирование в Maze</h3>
      <div class="st-test mb-ind">
        <div class="mb-eighty st-eight">
          <b class="mb-num">8</b>
          <span>пользователей прошли немодерируемое тестирование интерактивного прототипа</span>
        </div>
        <ol class="st-tasks">
          <li v-for="t in tasks" :key="t">{{ t }}</li>
        </ol>
      </div>
      <div class="mb-g2 mt-10">
        <div v-for="f in fixes" :key="f.was" class="mb-tile st-fix">
          <b class="mb-tt">{{ f.was }}</b>
          <p class="mb-now">Стало: {{ f.now }}</p>
        </div>
      </div>
      <div class="mb-outc">Тест помог доработать не только вид информации, но и её смысловую структуру</div>
    </section>

    <!-- 07 Системный подход -->
    <section id="system" class="mb-board">
      <div class="mb-bh">
        <div class="mb-bl"><span class="mb-bno">{07}</span><span class="mb-bey">Системный подход</span></div>
        <h2>Решения, <span>которые можно переиспользовать</span></h2>
        <p>
          Компонентный подход и паттерны UI-kit: единые блоки стоимости, информационные блоки, поля ввода и
          состояния элементов
        </p>
      </div>
      <div class="st-kit">
        <div class="st-ui">
          <span class="mb-kick">Поля ввода</span>
          <label class="st-in"><small>Default</small><span class="st-field">Имя гостя</span></label>
          <label class="st-in"><small>Focused</small><span class="st-field focus">Александр</span></label>
          <label class="st-in"><small>Error</small><span class="st-field err">Заполните поле</span></label>
        </div>
        <div class="st-ui">
          <span class="mb-kick">Состояния кнопки</span>
          <span class="st-btn">Продолжить</span>
          <span class="st-btn load">Обработка…</span>
          <span class="st-btn off">Недоступно</span>
        </div>
        <div class="st-ui">
          <span class="mb-kick">Информационные блоки</span>
          <span class="st-free">✓ Бесплатная отмена</span>
          <span class="st-warn">! Требуется депозит</span>
        </div>
        <div class="st-ui">
          <span class="mb-kick">Финансовые компоненты</span>
          <div class="st-row"><span>Проживание</span><b>30 000 ₽</b></div>
          <div class="st-row st-total"><span>Итого</span><b>32 000 ₽</b></div>
          <div class="st-dep"><div class="st-row"><span>Депозит</span><b>5 000 ₽</b></div></div>
        </div>
      </div>
      <div class="mb-g4 mt-10">
        <div v-for="w in systemWins" :key="w" class="mb-tile sm"><p>{{ w }}</p></div>
      </div>
    </section>

    <!-- 08 Команда -->
    <section id="team" class="mb-board violet">
      <div class="mb-bh">
        <div class="mb-bl"><span class="mb-bno">{08}</span><span class="mb-bey">Работа с командой</span></div>
        <h2>От гипотез <span>до всей аудитории</span></h2>
      </div>
      <div class="mb-pipe mb-ind">
        <template v-for="(step, i) in pipeline" :key="step">
          <span>{{ step }}</span>
          <i v-if="i < pipeline.length - 1" aria-hidden="true">→</i>
        </template>
      </div>
      <div class="mb-g3 mb-lines">
        <div v-for="item in team" :key="item.title">
          <b>{{ item.title }}</b>
          <p>{{ item.text }}</p>
        </div>
      </div>
    </section>

    <!-- 09 Результаты -->
    <section id="results" class="mb-board dark">
      <div class="mb-bh">
        <div class="mb-bl"><span class="mb-bno">{09}</span><span class="mb-bey">Результаты</span></div>
        <h2>Больше броней, <span>меньше отказов и вопросов</span></h2>
      </div>
      <div class="mb-nums st-nums">
        <div class="key">
          <span>Конверсия из карточки объекта в бронирование</span>
          <b class="mb-num">+29,3%</b>
          <div class="st-bars" aria-label="До редизайна 4,1%, после 5,3%">
            <div><small>До</small><i style="width: 77%"></i><em class="mb-num">4,1%</em></div>
            <div><small>После</small><i class="on" style="width: 100%"></i><em class="mb-num">5,3%</em></div>
          </div>
          <em>+1,2 процентного пункта</em>
        </div>
        <div>
          <span>Отказы на чекауте</span>
          <b class="mb-num">−22%</b>
          <em>относительно исходного показателя</em>
        </div>
        <div>
          <span>Обращения в поддержку</span>
          <b class="mb-num">−30%</b>
          <em>по условиям бронирования</em>
        </div>
        <div>
          <span>Шаги оформления</span>
          <div class="st-dots" aria-label="Было 4 шага, стало 2">
            <div><i v-for="n in 4" :key="n" class="mb-num">{{ n }}</i><small>до</small></div>
            <div class="on"><i v-for="n in 2" :key="n" class="mb-num">{{ n }}</i><small>после</small></div>
          </div>
          <em>сокращение на 50%</em>
        </div>
      </div>
      <div class="mb-howm">
        <span class="mb-kick">Как измеряли</span>
        Сравнили продуктовые показатели до и после релиза за первый месяц работы нового сценария. Такое сравнение не
        позволяет изолировать влияние каждого отдельного решения
      </div>
    </section>

    <!-- 10 Вклад и дальше -->
    <section id="next" class="mb-board">
      <div class="mb-bh">
        <div class="mb-bl"><span class="mb-bno">{10}</span><span class="mb-bey">Вклад и следующие шаги</span></div>
        <h2>Полный цикл — <span>от аудита до релиза</span></h2>
        <p>
          Анализ текущего опыта, гипотезы, новый сценарий, проверка решений и подготовка интерфейсов к реализации
        </p>
      </div>
      <h3 class="mb-sub">Следующие итерации</h3>
      <div class="mb-g3">
        <div v-for="item in next" :key="item.title" class="mb-tile">
          <b class="mb-tt">{{ item.title }}</b>
          <p>{{ item.text }}</p>
        </div>
      </div>
      <div class="mb-bigout">
        <span class="mb-kick">Главный результат</span>
        <p>
          Убрала два барьера: <span class="hl">непрозрачные</span> условия брони и лишние шаги оформления
        </p>
      </div>
      <div class="mb-endmark st-endmark" role="img" aria-label="staylo">stayl<i></i></div>
      <div class="mb-foot2">
        <span>UX/UI Designer · Сервис бронирования жилья</span>
        <span>Интерфейсы в схемах условные, суммы — для примера</span>
      </div>
    </section>
  </div>
</template>
