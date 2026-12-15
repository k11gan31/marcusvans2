document.addEventListener('DOMContentLoaded', () => {
    const wrapper = document.querySelector('.terminal-wrapper');
    const navButtons = document.querySelectorAll('.nav-btn');
    const tabPanels = document.querySelectorAll('.tab-panel');
    const jumpButtons = document.querySelectorAll('[data-jump]');
    const burgerBtn = document.getElementById('burgerBtn');
    const mainNav = document.getElementById('mainNav');

    // Переключение вкладок
    function switchTab(tabId) {
        navButtons.forEach(btn => {
            btn.classList.toggle('active', btn.dataset.tab === tabId);
        });

        tabPanels.forEach(panel => {
            panel.classList.toggle('active', panel.id === `tab-${tabId}`);
        });

        // Если открыт не главный экран, включаем режим чтения (приглушаем бойца на фоне)
        if (tabId === 'overview') {
            wrapper.classList.remove('reading-mode');
        } else {
            wrapper.classList.add('reading-mode');
        }

        mainNav.classList.remove('open');
    }

    navButtons.forEach(btn => {
        btn.addEventListener('click', () => switchTab(btn.dataset.tab));
    });

    jumpButtons.forEach(btn => {
        btn.addEventListener('click', () => switchTab(btn.dataset.jump));
    });

    // Мобильное меню
    burgerBtn.addEventListener('click', () => {
        mainNav.classList.toggle('open');
    });

    // База данных вооружения Маркуса Вэнса
    const weaponsData = {
        m4: {
            title: 'M4A1 CARBINE + M203 GRENADE LAUNCHER',
            subtitle: 'ОСНОВНОЙ ШТУРМОВОЙ КОМПЛЕКС // ПРОВЕРЕНО В БОЯХ ССО',
            desc: 'Основное оружие Маркуса Вэнса, освоенное им до автоматизма ещё во время службы в 75-м полку рейнджеров и отряде «Дельта». Подствольный 40-мм гранатомёт M203 применяется для мгновенного подавления огневых точек в плотной застройке, постановки дымовых завес при эвакуации раненых и поражения скоплений заражённых в узких проулках Манхэттена.',
            specs: [
                { label: 'КАЛИБР СТВОЛА', val: '5.56×45 мм NATO' },
                { label: 'ГРАНАТОМЁТ', val: '40×46 мм (ОФ / Дым)' },
                { label: 'ПРИЦЕЛЬНЫЙ КОМПЛЕКС', val: 'Коллиматор + ЛЦУ AN/PEQ-15' },
                { label: 'БОЕКОМПЛЕКТ', val: '8 магазинов + 6 выстрелов 40 мм' }
            ]
        },
        sidearm: {
            title: 'BERETTA M9A1 / SIG SAUER P226',
            subtitle: 'ОРУЖИЕ ПОСЛЕДНЕГО ШАНСА // БЛИЖНИЙ КОНТАКТ',
            desc: 'Штатный полуавтоматический пистолет для работы в тесных помещениях, на лестничных маршах и при задержке основного ствола. Оснащён подствольным тактическим фонарём для зачистки обесточенных зданий карантинной зоны.',
            specs: [
                { label: 'КАЛИБР', val: '9×19 мм Parabellum' },
                { label: 'ЁМКОСТЬ МАГАЗИНА', val: '15 патронов (+1 в стволе)' },
                { label: 'РЕЖИМ ОГНЯ', val: 'Одиночный (DA/SA)' },
                { label: 'ДОПОЛНИТЕЛЬНО', val: 'Тактический фонарь SureFire' }
            ]
        },
        gear: {
            title: 'ЭКИПИРОВКА «BLACKWATCH CBRN-TAC»',
            subtitle: 'ЗАЩИТА ОТ ПАТОГЕНА «ЧЁРНЫЙ СВЕТ» И УДАРНЫХ НАГРУЗОК',
            desc: 'Модифицированный тактический костюм «Чёрного Дозора» с герметичным респираторным модулем замкнутого цикла, исключающим воздушно-капельное и аэрозольное заражение. Усиленные керамические бронеплиты защищают торс от кинетических ударов мутировавших носителей.',
            specs: [
                { label: 'ЗАЩИТА ОРГАНОВ ДЫХАНИЯ', val: 'Противогаз с фильтром P100 / Bio' },
                { label: 'КЛАСС БРОНЕЗАЩИТЫ', val: 'NIJ Level IV (керамика)' },
                { label: 'ОПТИКА', val: 'Шлем с ПНВ и тепловизором' },
                { label: 'СВЯЗЬ', val: 'Зашифрованный канал ОТГ «Грифон»' }
            ]
        }
    };

    const weaponCards = document.querySelectorAll('.weapon-card');
    const weaponDetailsBox = document.getElementById('weaponDetails');

    function renderWeapon(key) {
        const w = weaponsData[key];
        if (!w) return;

        weaponDetailsBox.innerHTML = `
            <div class="wd-header">
                <h3>${w.title}</h3>
                <div class="wd-subtitle">${w.subtitle}</div>
                <p class="wd-desc">${w.desc}</p>
            </div>
            <div class="wd-specs">
                ${w.specs.map(s => `<div><span>${s.label}</span><strong>${s.val}</strong></div>`).join('')}
            </div>
        `;
    }

    weaponCards.forEach(card => {
        card.addEventListener('click', () => {
            weaponCards.forEach(c => c.classList.remove('active'));
            card.classList.add('active');
            renderWeapon(card.dataset.weapon);
        });
    });

    // Инициализируем первый ствол (M4 + M203)
    renderWeapon('m4');

    // Лайтбокс для фотографий со службы
    const lightbox = document.getElementById('lightbox');
    const lightboxImg = document.getElementById('lightboxImg');
    const lightboxCaption = document.getElementById('lightboxCaption');
    const lightboxClose = document.getElementById('lightboxClose');
    const photoItems = document.querySelectorAll('.photo-item');

    photoItems.forEach(item => {
        item.addEventListener('click', () => {
            lightboxImg.src = item.dataset.full;
            lightboxCaption.textContent = item.dataset.caption;
            lightbox.classList.add('open');
        });
    });

    lightboxClose.addEventListener('click', () => lightbox.classList.remove('open'));
    lightbox.addEventListener('click', (e) => {
        if (e.target === lightbox) lightbox.classList.remove('open');
    });
});
