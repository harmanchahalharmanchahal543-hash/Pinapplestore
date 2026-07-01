<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Pineapple Store — Intelligent & Optimized</title>
  <style>
    /* ============================================================
       Apple App Store – Inspired Design (Performance Optimized)
       ============================================================ */
    :root {
      --bg: #f2f2f7;
      --card-bg: rgba(255, 255, 255, 0.85);
      --primary: #007aff;
      --primary-hover: #0055cc;
      --label: #1c1c1e;
      --secondary-label: #6c6c70;
      --tertiary-label: #8e8e93;
      --border: rgba(60, 60, 67, 0.08);
      --shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
      --radius: 20px;
      --max-width: 1100px;
      --nav-height: 70px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      height: 100%;
      font-family: -apple-system, "SF Pro Display", "SF Pro Text", system-ui, sans-serif;
      background: var(--bg);
      color: var(--label);
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }
    a { text-decoration: none; color: var(--primary); }

    /* ----- Glassmorphism (lightweight) ----- */
    .glass {
      background: var(--card-bg);
      backdrop-filter: blur(20px) saturate(180%);
      -webkit-backdrop-filter: blur(20px) saturate(180%);
      border: 1px solid rgba(255, 255, 255, 0.6);
      box-shadow: var(--shadow);
      will-change: transform, box-shadow;
    }

    /* ----- Header (sticky) ----- */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      padding: 12px 20px 16px;
      background: rgba(242, 242, 247, 0.8);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border-bottom: 1px solid var(--border);
    }
    .header-row {
      max-width: var(--max-width);
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .brand .logo { font-size: 28px; line-height: 1; }
    .brand .title {
      font-weight: 700;
      font-size: 20px;
      letter-spacing: -0.5px;
    }
    .brand .sub {
      font-size: 13px;
      color: var(--secondary-label);
      font-weight: 400;
    }
    .profile-btn {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: var(--primary);
      color: #fff;
      font-weight: 600;
      font-size: 16px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      border: none;
      transition: background 0.2s;
      will-change: transform;
    }
    .profile-btn.guest {
      background: #e5e5ea;
      color: var(--primary);
    }
    .profile-btn:active { transform: scale(0.95); }

    /* ----- Search bar ----- */
    .search-wrap {
      max-width: var(--max-width);
      margin: 12px auto 0;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .search-wrap input {
      flex: 1;
      padding: 12px 16px;
      border-radius: 14px;
      border: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.9);
      font-size: 16px;
      outline: none;
      color: var(--label);
      transition: border 0.2s, box-shadow 0.2s;
    }
    .search-wrap input:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(0, 122, 255, 0.15);
    }
    .search-wrap .cancel {
      background: none;
      border: none;
      color: var(--primary);
      font-weight: 600;
      font-size: 16px;
      cursor: pointer;
      display: none;
      padding: 4px 0;
    }
    .search-wrap .cancel.visible { display: block; }

    /* ----- Suggestions (debounced) ----- */
    .suggestions {
      max-width: var(--max-width);
      margin: 4px auto 0;
      background: var(--card-bg);
      border-radius: 14px;
      box-shadow: 0 8px 30px rgba(0,0,0,0.1);
      display: none;
      overflow: hidden;
      border: 1px solid var(--border);
      will-change: opacity, transform;
    }
    .suggestions.show { display: block; }
    .suggestions .suggestion-item {
      padding: 12px 16px;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 12px;
      border-bottom: 1px solid var(--border);
      transition: background 0.1s;
    }
    .suggestions .suggestion-item:last-child { border-bottom: none; }
    .suggestions .suggestion-item:hover { background: rgba(0, 122, 255, 0.05); }
    .suggestions .suggestion-item .icon {
      font-size: 18px;
      width: 28px;
      text-align: center;
      color: var(--secondary-label);
    }
    .suggestions .suggestion-item .text { font-weight: 500; flex: 1; }
    .suggestions .suggestion-item .sub {
      font-size: 13px;
      color: var(--secondary-label);
    }

    /* ----- Main content ----- */
    main {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 20px 20px 120px;
    }

    /* Hero */
    .hero {
      border-radius: var(--radius);
      overflow: hidden;
      margin-bottom: 24px;
      background: linear-gradient(135deg, #f2f2f7, #e5e5ea);
      position: relative;
      min-height: 180px;
      display: flex;
      align-items: flex-end;
      padding: 24px;
      cursor: pointer;
      transition: transform 0.2s;
      will-change: transform;
    }
    .hero:hover { transform: scale(1.01); }
    .hero .scrim {
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(0,0,0,0.5), transparent);
    }
    .hero .content {
      position: relative;
      z-index: 1;
      color: #fff;
    }
    .hero .content .eyebrow {
      font-size: 12px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      opacity: 0.8;
    }
    .hero .content h2 {
      font-size: 26px;
      font-weight: 700;
      margin: 4px 0 6px;
    }
    .hero .content p {
      font-size: 14px;
      opacity: 0.9;
      max-width: 400px;
    }
    .hero .content .btn {
      margin-top: 12px;
      background: #fff;
      color: var(--primary);
      border: none;
      padding: 8px 20px;
      border-radius: 30px;
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      transition: background 0.2s, transform 0.1s;
      will-change: transform;
    }
    .hero .content .btn:active { transform: scale(0.95); }
    .hero .content .btn:hover { background: #f0f0f0; }

    /* Category chips */
    .chips {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 16px;
      scrollbar-width: none;
      -ms-overflow-style: none;
    }
    .chips::-webkit-scrollbar { display: none; }
    .chip {
      flex: none;
      padding: 6px 18px;
      border-radius: 30px;
      background: rgba(255,255,255,0.7);
      border: 1px solid var(--border);
      font-weight: 600;
      font-size: 14px;
      color: var(--label);
      cursor: pointer;
      transition: all 0.2s;
      backdrop-filter: blur(10px);
      will-change: transform, background;
    }
    .chip.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }
    .chip:active { transform: scale(0.95); }

    /* Section header */
    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin: 12px 0 14px;
    }
    .section-header h3 {
      font-size: 22px;
      font-weight: 700;
      letter-spacing: -0.3px;
    }
    .section-header .count {
      color: var(--secondary-label);
      font-size: 14px;
    }

    /* Grid (auto columns) */
    .grid {
      display: grid;
      gap: 16px;
      grid-template-columns: 1fr;
    }
    @media (min-width: 600px) {
      .grid { grid-template-columns: repeat(2, 1fr); }
    }
    @media (min-width: 1000px) {
      .grid { grid-template-columns: repeat(3, 1fr); }
    }
    .grid.list-view {
      display: flex;
      flex-direction: column;
    }
    .grid.list-view .card {
      flex-direction: row;
      padding: 14px;
      gap: 16px;
      align-items: center;
    }
    .grid.list-view .card .card-icon {
      width: 56px;
      height: 56px;
      border-radius: 14px;
    }
    .grid.list-view .card .card-meta { flex: 1; }
    .grid.list-view .card .card-foot {
      flex: none;
      margin-top: 0;
    }

    /* Card */
    .card {
      background: var(--card-bg);
      border-radius: var(--radius);
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
      transition: transform 0.15s, box-shadow 0.15s;
      cursor: pointer;
      will-change: transform, box-shadow;
    }
    .card:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 24px rgba(0,0,0,0.06);
    }
    .card-head {
      display: flex;
      gap: 14px;
      align-items: center;
    }
    .card-icon {
      width: 72px;
      height: 72px;
      border-radius: 18px;
      object-fit: cover;
      background: #f2f2f7;
      border: 1px solid var(--border);
    }
    .card-meta { flex: 1; min-width: 0; }
    .card-name {
      font-weight: 700;
      font-size: 16px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .card-sub {
      font-size: 13px;
      color: var(--secondary-label);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .card-rating {
      font-size: 13px;
      color: var(--secondary-label);
      display: flex;
      align-items: center;
      gap: 4px;
    }
    .card-rating .stars { color: #ffb340; letter-spacing: 1px; }
    .card-foot {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 4px;
    }
    .card-foot .desc {
      font-size: 13px;
      color: var(--secondary-label);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      flex: 1;
      margin-right: 10px;
    }
    .card-foot .btn {
      padding: 6px 18px;
      border-radius: 30px;
      border: none;
      background: rgba(0, 122, 255, 0.1);
      color: var(--primary);
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      transition: all 0.2s;
      min-width: 72px;
      text-align: center;
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      will-change: transform, background;
    }
    .card-foot .btn:active { transform: scale(0.95); }
    .card-foot .btn.primary {
      background: var(--primary);
      color: #fff;
    }
    .card-foot .btn.loading {
      opacity: 0.7;
      pointer-events: none;
    }
    .card-foot .btn .progress-bar {
      position: absolute;
      bottom: 0;
      left: 0;
      height: 3px;
      background: var(--primary);
      width: 0%;
      border-radius: 0 0 30px 30px;
      transition: width 0.1s linear;
      will-change: width;
    }
    .card-foot .btn .spinner {
      width: 16px;
      height: 16px;
      border: 2px solid rgba(0,0,0,0.1);
      border-top: 2px solid var(--primary);
      border-radius: 50%;
      animation: spin 0.8s linear infinite;
      display: inline-block;
    }
    .card-foot .btn.primary .spinner { border-top-color: #fff; }
    @keyframes spin { to { transform: rotate(360deg); } }

    /* Suggested horizontal scroll */
    .suggested {
      margin: 16px 0 20px;
    }
    .suggested-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 10px;
    }
    .suggested-header h4 {
      font-size: 18px;
      font-weight: 700;
    }
    .suggested-header .more {
      color: var(--primary);
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
    }
    .suggested-scroll {
      display: flex;
      gap: 14px;
      overflow-x: auto;
      padding-bottom: 8px;
      scrollbar-width: none;
      -ms-overflow-style: none;
    }
    .suggested-scroll::-webkit-scrollbar { display: none; }
    .suggest-item {
      flex: 0 0 140px;
      background: var(--card-bg);
      border-radius: 16px;
      padding: 12px;
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
      cursor: pointer;
      transition: transform 0.2s;
      will-change: transform;
    }
    .suggest-item:hover { transform: scale(1.02); }
    .suggest-item img {
      width: 100%;
      height: 110px;
      object-fit: cover;
      border-radius: 12px;
      background: #f2f2f7;
    }
    .suggest-item .title {
      font-weight: 600;
      font-size: 13px;
      margin-top: 6px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .suggest-item .sub {
      font-size: 12px;
      color: var(--secondary-label);
    }

    /* Load more */
    .load-more {
      text-align: center;
      margin-top: 20px;
    }
    .load-more button {
      padding: 10px 30px;
      border-radius: 30px;
      border: 1px solid var(--border);
      background: var(--card-bg);
      font-weight: 600;
      font-size: 15px;
      color: var(--primary);
      cursor: pointer;
      transition: all 0.2s;
      will-change: transform;
    }
    .load-more button:active { transform: scale(0.95); }
    .load-more button:hover { background: #fff; }

    /* Bottom Nav */
    .nav {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(255,255,255,0.8);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border-top: 1px solid var(--border);
      display: flex;
      justify-content: space-around;
      align-items: center;
      height: var(--nav-height);
      padding-bottom: env(safe-area-inset-bottom);
      z-index: 200;
    }
    .nav button {
      background: none;
      border: none;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      font-size: 11px;
      font-weight: 500;
      color: var(--secondary-label);
      cursor: pointer;
      padding: 4px 12px;
      transition: color 0.2s;
      will-change: color;
    }
    .nav button svg {
      width: 24px;
      height: 24px;
      fill: none;
      stroke: currentColor;
      stroke-width: 2;
      stroke-linecap: round;
      stroke-linejoin: round;
    }
    .nav button.active { color: var(--primary); }

    /* Dropdown */
    .dropdown {
      position: fixed;
      right: 20px;
      top: 80px;
      background: var(--card-bg);
      backdrop-filter: blur(30px);
      -webkit-backdrop-filter: blur(30px);
      border-radius: 18px;
      padding: 8px 0;
      min-width: 220px;
      box-shadow: 0 20px 60px rgba(0,0,0,0.15);
      border: 1px solid var(--border);
      display: none;
      z-index: 300;
      will-change: opacity, transform;
    }
    .dropdown.show { display: block; }
    .dropdown .profile-info {
      padding: 12px 16px;
      border-bottom: 1px solid var(--border);
    }
    .dropdown .profile-info .name { font-weight: 700; }
    .dropdown .profile-info .email {
      font-size: 13px;
      color: var(--secondary-label);
    }
    .dropdown button {
      display: block;
      width: 100%;
      padding: 10px 16px;
      border: none;
      background: none;
      text-align: left;
      font-size: 15px;
      font-weight: 500;
      color: var(--label);
      cursor: pointer;
      transition: background 0.1s;
    }
    .dropdown button:hover {
      background: rgba(0, 122, 255, 0.05);
      color: var(--primary);
    }
    .dropdown .divider {
      height: 1px;
      background: var(--border);
      margin: 4px 0;
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.3);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 1000;
      padding: 20px;
      will-change: opacity;
    }
    .modal {
      background: var(--card-bg);
      border-radius: 24px;
      padding: 24px;
      max-width: 600px;
      width: 100%;
      max-height: 90vh;
      overflow-y: auto;
      box-shadow: 0 40px 80px rgba(0,0,0,0.2);
      border: 1px solid var(--border);
      will-change: transform, opacity;
    }
    .modal h3 {
      font-size: 22px;
      font-weight: 700;
      margin-bottom: 16px;
    }
    .modal .form-group {
      margin-bottom: 14px;
    }
    .modal .form-group label {
      display: block;
      font-weight: 600;
      font-size: 14px;
      margin-bottom: 4px;
      color: var(--secondary-label);
    }
    .modal .form-group input,
    .modal .form-group textarea,
    .modal .form-group select {
      width: 100%;
      padding: 10px 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: rgba(255,255,255,0.8);
      font-size: 15px;
      font-family: inherit;
      transition: border 0.2s;
    }
    .modal .form-group input:focus,
    .modal .form-group textarea:focus {
      border-color: var(--primary);
      outline: none;
    }
    .modal .form-group textarea {
      resize: vertical;
      min-height: 80px;
    }
    .modal .actions {
      display: flex;
      gap: 10px;
      justify-content: flex-end;
      margin-top: 20px;
    }
    .modal .actions button {
      padding: 8px 24px;
      border-radius: 30px;
      border: none;
      font-weight: 600;
      font-size: 15px;
      cursor: pointer;
      transition: background 0.2s, transform 0.1s;
      will-change: transform;
    }
    .modal .actions button:active { transform: scale(0.95); }
    .modal .actions .btn-primary {
      background: var(--primary);
      color: #fff;
    }
    .modal .actions .btn-primary:hover { background: var(--primary-hover); }
    .modal .actions .btn-secondary {
      background: #e5e5ea;
      color: var(--label);
    }
    .modal .actions .btn-secondary:hover { background: #d1d1d6; }
    .modal .actions .btn-danger {
      background: #ff3b30;
      color: #fff;
    }
    .modal .actions .btn-danger:hover { background: #e0312a; }

    /* Settings toggles */
    .toggle-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
    }
    .toggle-row:last-child { border-bottom: none; }
    .toggle {
      width: 50px;
      height: 30px;
      background: #e5e5ea;
      border-radius: 30px;
      cursor: pointer;
      transition: background 0.2s;
      position: relative;
      will-change: background, transform;
    }
    .toggle.active { background: var(--primary); }
    .toggle::after {
      content: '';
      position: absolute;
      top: 3px;
      left: 3px;
      width: 24px;
      height: 24px;
      background: white;
      border-radius: 50%;
      transition: transform 0.2s;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
      will-change: transform;
    }
    .toggle.active::after { transform: translateX(20px); }

    /* Toast */
    #toast {
      position: fixed;
      bottom: 100px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: rgba(0,0,0,0.8);
      color: #fff;
      padding: 10px 24px;
      border-radius: 30px;
      font-weight: 500;
      font-size: 14px;
      opacity: 0;
      transition: opacity 0.3s, transform 0.3s;
      pointer-events: none;
      z-index: 500;
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      will-change: opacity, transform;
    }
    #toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    .muted { color: var(--secondary-label); }
    .flex { display: flex; gap: 12px; align-items: center; }
    .flex-col { display: flex; flex-direction: column; gap: 8px; }
    .mt-2 { margin-top: 12px; }
    .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; }

    /* Dark mode (automatic & manual) */
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #1c1c1e;
        --card-bg: rgba(44, 44, 46, 0.85);
        --label: #fff;
        --secondary-label: #98989e;
        --tertiary-label: #636366;
        --border: rgba(255,255,255,0.08);
        --shadow: 0 2px 12px rgba(0,0,0,0.2);
      }
      header {
        background: rgba(28, 28, 30, 0.8);
        border-bottom-color: var(--border);
      }
      .search-wrap input {
        background: rgba(44, 44, 46, 0.8);
        color: #fff;
        border-color: var(--border);
      }
      .chip {
        background: rgba(44, 44, 46, 0.6);
        color: #fff;
      }
      .chip.active {
        background: var(--primary);
        color: #fff;
      }
      .nav {
        background: rgba(28, 28, 30, 0.8);
        border-top-color: var(--border);
      }
      .dropdown {
        background: rgba(44, 44, 46, 0.95);
      }
      .modal {
        background: rgba(44, 44, 46, 0.95);
      }
      .modal .form-group input,
      .modal .form-group textarea,
      .modal .form-group select {
        background: rgba(60, 60, 70, 0.8);
        color: #fff;
        border-color: var(--border);
      }
      .hero {
        background: linear-gradient(135deg, #2c2c2e, #1c1c1e);
      }
      .suggest-item {
        background: rgba(44, 44, 46, 0.6);
      }
      .card-foot .btn {
        background: rgba(0, 122, 255, 0.2);
        color: var(--primary);
      }
      .card-foot .btn.primary {
        background: var(--primary);
        color: #fff;
      }
      .card-foot .btn .spinner {
        border-color: rgba(255,255,255,0.2);
        border-top-color: var(--primary);
      }
      .card-foot .btn.primary .spinner { border-top-color: #fff; }
      .modal .actions .btn-secondary {
        background: #3a3a3c;
        color: #fff;
      }
      .modal .actions .btn-secondary:hover { background: #4a4a4c; }
      .toggle {
        background: #3a3a3c;
      }
      .toggle.active { background: var(--primary); }
    }

    .dark-mode {
      --bg: #1c1c1e;
      --card-bg: rgba(44, 44, 46, 0.85);
      --label: #fff;
      --secondary-label: #98989e;
      --tertiary-label: #636366;
      --border: rgba(255,255,255,0.08);
      --shadow: 0 2px 12px rgba(0,0,0,0.2);
    }
    .dark-mode header {
      background: rgba(28, 28, 30, 0.8);
      border-bottom-color: var(--border);
    }
    .dark-mode .search-wrap input {
      background: rgba(44, 44, 46, 0.8);
      color: #fff;
      border-color: var(--border);
    }
    .dark-mode .chip {
      background: rgba(44, 44, 46, 0.6);
      color: #fff;
    }
    .dark-mode .chip.active {
      background: var(--primary);
      color: #fff;
    }
    .dark-mode .nav {
      background: rgba(28, 28, 30, 0.8);
      border-top-color: var(--border);
    }
    .dark-mode .dropdown {
      background: rgba(44, 44, 46, 0.95);
    }
    .dark-mode .modal {
      background: rgba(44, 44, 46, 0.95);
    }
    .dark-mode .modal .form-group input,
    .dark-mode .modal .form-group textarea,
    .dark-mode .modal .form-group select {
      background: rgba(60, 60, 70, 0.8);
      color: #fff;
      border-color: var(--border);
    }
    .dark-mode .hero {
      background: linear-gradient(135deg, #2c2c2e, #1c1c1e);
    }
    .dark-mode .suggest-item {
      background: rgba(44, 44, 46, 0.6);
    }
    .dark-mode .card-foot .btn {
      background: rgba(0, 122, 255, 0.2);
      color: var(--primary);
    }
    .dark-mode .card-foot .btn.primary {
      background: var(--primary);
      color: #fff;
    }
    .dark-mode .card-foot .btn .spinner {
      border-color: rgba(255,255,255,0.2);
      border-top-color: var(--primary);
    }
    .dark-mode .card-foot .btn.primary .spinner { border-top-color: #fff; }
    .dark-mode .modal .actions .btn-secondary {
      background: #3a3a3c;
      color: #fff;
    }
    .dark-mode .modal .actions .btn-secondary:hover { background: #4a4a4c; }
    .dark-mode .toggle {
      background: #3a3a3c;
    }
    .dark-mode .toggle.active { background: var(--primary); }
  </style>
</head>
<body>
  <div id="app">
    <header>
      <div class="header-row">
        <div class="brand">
          <span class="logo">🍍</span>
          <div>
            <div class="title">Pineapple Store</div>
            <div class="sub">Discover &amp; download</div>
          </div>
        </div>
        <button class="profile-btn guest" id="profileBtn" aria-label="Profile">👤</button>
      </div>
      <div class="search-wrap">
        <input type="text" id="searchInput" placeholder="Search apps, games, stories..." autocomplete="off" />
        <button class="cancel" id="cancelSearch">Cancel</button>
      </div>
      <div class="suggestions" id="suggestions"></div>
    </header>

    <main>
      <div class="hero" id="heroCard">
        <div class="scrim"></div>
        <div class="content">
          <div class="eyebrow">App of the Day</div>
          <h2 id="heroTitle">Loading...</h2>
          <p id="heroDesc">Discover amazing apps</p>
          <button class="btn" id="heroAction">Get</button>
        </div>
      </div>

      <div class="chips" id="categoryChips">
        <div class="chip active" data-category="all">All</div>
        <div class="chip" data-category="Today">Today</div>
        <div class="chip" data-category="Apps">Apps</div>
        <div class="chip" data-category="Games">Games</div>
        <div class="chip" data-category="Arcade">Arcade</div>
      </div>

      <div class="suggested" id="suggestedSection">
        <div class="suggested-header">
          <h4>Suggested</h4>
          <span class="more" id="suggestedMore">See All ›</span>
        </div>
        <div class="suggested-scroll" id="suggestedScroll"></div>
      </div>

      <div class="section-header">
        <h3 id="sectionTitle">Featured</h3>
        <span class="count" id="appCount">0 apps</span>
      </div>

      <div class="grid" id="grid"></div>

      <div class="load-more">
        <button id="loadMoreBtn">Show more</button>
      </div>
    </main>

    <nav class="nav">
      <button class="active" data-view="featured">
        <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="4"/><path d="M12 2v3M12 19v3M4.2 4.2l2.1 2.1M17.7 17.7l2.1 2.1M2 12h3M19 12h3M4.2 19.8l2.1-2.1M17.7 6.3l2.1-2.1"/></svg>
        Today
      </button>
      <button data-view="categories">
        <svg viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="2"/><rect x="14" y="3" width="7" height="7" rx="2"/><rect x="3" y="14" width="7" height="7" rx="2"/><rect x="14" y="14" width="7" height="7" rx="2"/></svg>
        Apps
      </button>
      <button data-view="installed">
        <svg viewBox="0 0 24 24"><path d="M12 3v12"/><path d="M7 10l5 5 5-5"/><path d="M5 21h14"/></svg>
        Installed
      </button>
      <button data-view="about">
        <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 16v-5M12 8h.01"/></svg>
        About
      </button>
    </nav>

    <div class="dropdown" id="dropdown">
      <div class="profile-info" id="profileInfo">
        <div class="name">Guest</div>
        <div class="email">Sign in to upload</div>
      </div>
      <button id="settingsBtn">Settings</button>
      <button id="developerBtn">Developer Upload</button>
      <button id="fetchBtn">🌐 Import from Web</button>
      <button id="donateBtn">Donate</button>
      <div class="divider"></div>
      <button id="signInBtn">Sign in</button>
      <button id="signOutBtn" style="display:none;">Sign out</button>
    </div>

    <div id="modalRoot"></div>
    <div id="toast"></div>
  </div>

  <script>
    // ============================================================
    //  PINEAPPLE STORE — Fully Optimized & Intelligent
    // ============================================================

    // ---- Constants & Storage ----
    const STORAGE_KEY = 'pine_apps_v1';
    const INSTALLED_KEY = 'pine_installed_v1';
    const PROFILE_KEY = 'pine_profile_v1';
    const PREFS_KEY = 'pine_prefs_v1';
    const PAGE_SIZE = 9;

    // ---- Utilities ----
    const uid = (prefix = 'id') => prefix + '-' + Math.random().toString(36).slice(2, 9);
    const showToast = (msg) => {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.add('show');
      clearTimeout(el._hide);
      el._hide = setTimeout(() => el.classList.remove('show'), 2500);
    };
    const escapeHtml = (s) => String(s || '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":"&#39;"}[c]));

    // ---- Storage functions ----
    const loadApps = () => { try { return JSON.parse(localStorage.getItem(STORAGE_KEY)) || []; } catch (e) { return []; } };
    const saveApps = (a) => localStorage.setItem(STORAGE_KEY, JSON.stringify(a));
    const loadInstalled = () => { try { return new Set(JSON.parse(localStorage.getItem(INSTALLED_KEY) || '[]')); } catch (e) { return new Set(); } };
    const saveInstalled = (s) => localStorage.setItem(INSTALLED_KEY, JSON.stringify([...s]));
    const loadProfile = () => { try { return JSON.parse(localStorage.getItem(PROFILE_KEY) || 'null'); } catch (e) { return null; } };
    const saveProfile = (p) => localStorage.setItem(PROFILE_KEY, JSON.stringify(p));
    const loadPrefs = () => { try { return JSON.parse(localStorage.getItem(PREFS_KEY) || '{}'); } catch (e) { return {}; } };
    const savePrefs = (p) => localStorage.setItem(PREFS_KEY, JSON.stringify(p));

    // ---- Initial demo data ----
    const getDefaultApps = () => [
      { id: 'demo-1', title: 'Signal Analyzer', description: 'Visualize and analyze signals', author: 'Pine Labs', rating: 4.8, image: 'https://picsum.photos/seed/analyzer/400/400', category: 'Apps', link: 'https://www.example.com/download.apk' },
      { id: 'demo-2', title: 'Image Pro Suite', description: 'Filters, transforms and tools', author: 'ImageLab', rating: 4.6, image: 'https://picsum.photos/seed/imagepro/400/400', category: 'Apps', link: '' },
      { id: 'demo-3', title: 'Control Designer', description: 'Tuning and simulation', author: 'ControlCorp', rating: 4.7, image: 'https://picsum.photos/seed/control/400/400', category: 'Apps', link: '' },
      { id: 'demo-4', title: 'Optimization Toolkit', description: 'Solvers and problem templates', author: 'OptiWorks', rating: 4.9, image: 'https://picsum.photos/seed/opti/400/400', category: 'Apps', link: '' },
      { id: 'demo-5', title: 'Data Import Assistant', description: 'Import and clean datasets', author: 'DataForge', rating: 4.5, image: 'https://picsum.photos/seed/dataimport/400/400', category: 'Apps', link: '' },
      { id: 'demo-6', title: 'Pine Radio', description: 'Stations and playlists', author: 'Pine Labs', rating: 4.3, image: 'https://picsum.photos/seed/radio/400/400', category: 'Today', link: '' },
      { id: 'demo-7', title: 'FotoPine', description: 'Photo editor with filters', author: 'PixelWorks', rating: 4.4, image: 'https://picsum.photos/seed/fotopine/400/400', category: 'Apps', link: '' },
      { id: 'demo-8', title: 'Pine Weather', description: 'Beautiful forecasts & widgets', author: 'WeatherCorp', rating: 4.2, image: 'https://picsum.photos/seed/weather/400/400', category: 'Apps', link: '' },
      { id: 'demo-9', title: 'Tropical Run', description: 'Endless runner game', author: 'Game Studio', rating: 4.1, image: 'https://picsum.photos/seed/tropical/400/400', category: 'Games', link: '' },
      { id: 'demo-10', title: 'Ocean Adventure', description: 'Explore the deep sea', author: 'SeaLab', rating: 4.7, image: 'https://picsum.photos/seed/ocean/400/400', category: 'Games', link: '' },
      { id: 'demo-11', title: 'Travel Planner', description: 'Plan your trips effortlessly', author: 'TripTech', rating: 4.6, image: 'https://picsum.photos/seed/travel/400/400', category: 'Apps', link: '' },
      { id: 'demo-12', title: 'Castle Dungeon', description: 'Clear the dungeon to level up', author: 'AdventureWorks', rating: 4.8, image: 'https://picsum.photos/seed/castle/400/400', category: 'Games', link: '' },
    ];

    // ---- App state ----
    let apps = loadApps();
    if (!apps || apps.length === 0) {
      apps = getDefaultApps();
      saveApps(apps);
    }
    let installed = loadInstalled();
    let profile = loadProfile();
    let prefs = loadPrefs();

    if (prefs.darkMode) document.documentElement.classList.add('dark-mode');
    if (prefs.reduceMotion) document.body.style.setProperty('--transition-duration', '0s');

    let currentView = 'featured';
    let currentCategory = 'all';
    let currentQuery = '';
    let pageIndex = 0;
    let filteredApps = apps.slice();

    // ---- DOM refs (cached) ----
    const $ = (id) => document.getElementById(id);
    const grid = $('grid');
    const searchInput = $('searchInput');
    const cancelBtn = $('cancelSearch');
    const suggestionsEl = $('suggestions');
    const loadMoreBtn = $('loadMoreBtn');
    const profileBtn = $('profileBtn');
    const dropdown = $('dropdown');
    const profileInfo = $('profileInfo');
    const settingsBtn = $('settingsBtn');
    const developerBtn = $('developerBtn');
    const fetchBtn = $('fetchBtn');
    const donateBtn = $('donateBtn');
    const signInBtn = $('signInBtn');
    const signOutBtn = $('signOutBtn');
    const modalRoot = $('modalRoot');
    const heroCard = $('heroCard');
    const heroTitle = $('heroTitle');
    const heroDesc = $('heroDesc');
    const heroAction = $('heroAction');
    const sectionTitle = $('sectionTitle');
    const appCount = $('appCount');
    const categoryChips = $('categoryChips');
    const suggestedSection = $('suggestedSection');
    const suggestedScroll = $('suggestedScroll');
    const suggestedMore = $('suggestedMore');

    // ---- Helpers ----
    const renderStars = (rating) => {
      const full = Math.floor(rating);
      const half = rating - full >= 0.5 ? 1 : 0;
      const empty = 5 - full - half;
      return '★'.repeat(full) + (half ? '½' : '') + '☆'.repeat(empty);
    };

    // ---- Download logic ----
    const triggerDownload = (app) => {
      if (app.link && app.link.trim()) {
        window.open(app.link, '_blank');
        showToast('Download started from link');
        return;
      }
      if (app.apk && typeof app.apk === 'string' && app.apk.startsWith('data:')) {
        const link = document.createElement('a');
        link.href = app.apk;
        link.download = (app.title || 'app') + '.apk';
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        showToast('Downloading ' + app.title);
        return;
      }
      if (app.apk && typeof app.apk === 'object' && app.apk.name) {
        showToast('Large file: ' + app.apk.name + ' (' + (app.apk.size / (1024*1024)).toFixed(2) + ' MB) — only metadata stored');
        return;
      }
      showToast('No download link or file available');
    };

    // ---- Install simulation (with requestAnimationFrame) ----
    const simulateInstall = (button, id) => {
      if (button.classList.contains('loading')) return;
      button.classList.add('loading');
      button.disabled = true;
      const progress = document.createElement('span');
      progress.className = 'progress-bar';
      button.appendChild(progress);

      let startTime = performance.now();
      const duration = 1800 + Math.random() * 600;

      const updateProgress = (now) => {
        const elapsed = now - startTime;
        const p = Math.min(1, elapsed / duration);
        progress.style.width = (p * 100) + '%';
        if (p < 1) {
          requestAnimationFrame(updateProgress);
        } else {
          // Done
          installed.add(id);
          saveInstalled(installed);
          button.classList.remove('loading');
          button.classList.add('primary');
          button.textContent = 'Open';
          button.dataset.action = 'open';
          button.disabled = false;
          progress.remove();
          if (heroAction.dataset.id === id) {
            heroAction.textContent = 'Open';
            heroAction.dataset.action = 'open';
            heroAction.classList.add('primary');
          }
          refreshGrid();
          showToast('Installed successfully!');
        }
      };
      requestAnimationFrame(updateProgress);
    };

    // ---- Open app ----
    const openApp = (id) => {
      const app = apps.find(a => a.id === id);
      if (!app) return showToast('App not found');
      if (app.link) { window.open(app.link, '_blank'); return; }
      openDetail(id);
    };

    // ---- Detail modal ----
    const openDetail = (id) => {
      const app = apps.find(a => a.id === id);
      if (!app) return;
      const isInstalled = installed.has(app.id);
      modalRoot.innerHTML = `
        <div class="modal-backdrop" onclick="if(event.target===this) closeModal()">
          <div class="modal">
            <div style="display:flex;gap:16px;align-items:flex-start;flex-wrap:wrap;">
              <img src="${escapeHtml(app.image || '')}" style="width:100px;height:100px;border-radius:20px;object-fit:cover;border:1px solid var(--border);" alt="${escapeHtml(app.title)}" />
              <div style="flex:1;min-width:180px;">
                <h3 style="margin:0 0 4px;">${escapeHtml(app.title)}</h3>
                <div style="color:var(--secondary-label);">${escapeHtml(app.author || '')}</div>
                <div style="margin-top:6px;color:var(--secondary-label);">${escapeHtml(app.description || '')}</div>
                <div style="margin-top:4px;" class="card-rating">
                  <span class="stars">${renderStars(app.rating || 0)}</span>
                  <span>${app.rating ? app.rating.toFixed(1) : ''}</span>
                </div>
              </div>
              <div style="display:flex;flex-direction:column;gap:8px;min-width:120px;">
                <button class="btn primary" id="detailAction" data-id="${app.id}" data-action="${isInstalled ? 'open' : 'get'}">${isInstalled ? 'Open' : 'Get'}</button>
                <button class="btn" style="background:#ff3b30;color:#fff;" id="deleteApp">Delete</button>
                <button class="btn" style="background:#e5e5ea;color:var(--label);" onclick="closeModal()">Close</button>
              </div>
            </div>
          </div>
        </div>
      `;
      document.getElementById('detailAction').addEventListener('click', (e) => {
        const btn = e.currentTarget;
        const id = btn.dataset.id;
        const action = btn.dataset.action;
        if (action === 'get') {
          simulateInstall(btn, id);
          setTimeout(() => {
            if (installed.has(id)) {
              btn.textContent = 'Open';
              btn.dataset.action = 'open';
              btn.classList.add('primary');
            }
          }, 200);
        } else if (action === 'open') {
          openApp(id);
        }
      });
      document.getElementById('deleteApp').addEventListener('click', () => {
        if (confirm(`Delete "${app.title}" permanently?`)) {
          apps = apps.filter(a => a.id !== app.id);
          saveApps(apps);
          installed.delete(app.id);
          saveInstalled(installed);
          closeModal();
          refreshGrid();
          showToast(`"${app.title}" deleted`);
        }
      });
    };
    const closeModal = () => { modalRoot.innerHTML = ''; };
    window.closeModal = closeModal;

    // ---- Filtering ----
    const filterApps = (q, category, view) => {
      let result = apps.slice();
      if (q) {
        const low = q.toLowerCase();
        result = result.filter(a =>
          (a.title + ' ' + a.description + ' ' + (a.author||'') + ' ' + (a.category||'')).toLowerCase().includes(low)
        );
      }
      if (category && category !== 'all') {
        result = result.filter(a => (a.category || 'Apps') === category);
      }
      if (view === 'installed') {
        result = result.filter(a => installed.has(a.id));
      }
      return result;
    };

    // ---- Rendering ----
    const createCard = (app) => {
      const el = document.createElement('div');
      el.className = 'card glass';
      el.dataset.id = app.id;
      const isInstalled = installed.has(app.id);
      el.innerHTML = `
        <div class="card-head">
          <img class="card-icon" src="${escapeHtml(app.image || '')}" alt="${escapeHtml(app.title)}" loading="lazy" />
          <div class="card-meta">
            <div class="card-name">${escapeHtml(app.title)}</div>
            <div class="card-sub">${escapeHtml(app.author || '')}</div>
            <div class="card-rating">
              <span class="stars">${renderStars(app.rating || 0)}</span>
              <span>${app.rating ? app.rating.toFixed(1) : ''}</span>
            </div>
          </div>
        </div>
        <div class="card-foot">
          <span class="desc">${escapeHtml(app.description || '')}</span>
          <button class="btn ${isInstalled ? 'primary' : ''}" data-id="${app.id}" data-action="${isInstalled ? 'open' : 'get'}">${isInstalled ? 'Open' : 'Get'}</button>
        </div>
      `;
      const btn = el.querySelector('.btn');
      btn.addEventListener('click', (e) => {
        e.stopPropagation();
        const id = btn.dataset.id;
        const action = btn.dataset.action;
        if (action === 'get') simulateInstall(btn, id);
        else if (action === 'open') openApp(id);
      });
      el.addEventListener('click', () => openDetail(app.id));
      return el;
    };

    const renderPage = (reset = false) => {
      if (reset) { grid.innerHTML = ''; pageIndex = 0; }
      const start = pageIndex * PAGE_SIZE;
      const end = start + PAGE_SIZE;
      const slice = filteredApps.slice(start, end);
      slice.forEach(app => grid.appendChild(createCard(app)));
      pageIndex++;
      loadMoreBtn.style.display = (end >= filteredApps.length) ? 'none' : '';
      appCount.textContent = filteredApps.length + ' apps';
    };

    const renderHero = () => {
      if (!apps.length) { heroCard.style.display = 'none'; return; }
      const app = apps[0];
      heroTitle.textContent = app.title;
      heroDesc.textContent = app.description || '';
      const isInstalled = installed.has(app.id);
      heroAction.textContent = isInstalled ? 'Open' : 'Get';
      heroAction.dataset.id = app.id;
      heroAction.dataset.action = isInstalled ? 'open' : 'get';
      heroCard.style.display = 'flex';
      heroCard.style.backgroundImage = app.image ? `url(${app.image})` : 'linear-gradient(135deg, #f2f2f7, #e5e5ea)';
      heroCard.style.backgroundSize = 'cover';
      heroCard.style.backgroundPosition = 'center';
      const newAction = heroAction.cloneNode(true);
      heroAction.replaceWith(newAction);
      newAction.addEventListener('click', (e) => {
        e.stopPropagation();
        const id = newAction.dataset.id;
        const action = newAction.dataset.action;
        if (action === 'get') simulateInstall(newAction, id);
        else if (action === 'open') openApp(id);
      });
      heroCard.onclick = () => openDetail(app.id);
    };

    const renderSuggested = () => {
      const items = apps.slice(0, 8);
      suggestedScroll.innerHTML = items.map(app => `
        <div class="suggest-item" data-id="${app.id}">
          <img src="${escapeHtml(app.image || '')}" alt="${escapeHtml(app.title)}" loading="lazy" />
          <div class="title">${escapeHtml(app.title)}</div>
          <div class="sub">${escapeHtml(app.author || '')}</div>
        </div>
      `).join('');
      suggestedScroll.querySelectorAll('.suggest-item').forEach(el => {
        el.addEventListener('click', () => openDetail(el.dataset.id));
      });
    };

    const refreshGrid = () => {
      filteredApps = filterApps(currentQuery, currentCategory, currentView);
      grid.innerHTML = '';
      pageIndex = 0;
      renderPage(true);
      renderHero();
      renderSuggested();
      // Update UI
      if (currentView === 'installed') {
        sectionTitle.textContent = 'Installed Apps';
      } else if (currentCategory !== 'all') {
        sectionTitle.textContent = currentCategory;
      } else {
        sectionTitle.textContent = 'Featured';
      }
      const showSuggested = (currentQuery === '' && currentView === 'featured' && currentCategory === 'all');
      suggestedSection.style.display = showSuggested ? '' : 'none';
      grid.classList.toggle('list-view', currentQuery !== '');
      heroCard.style.display = (currentView === 'installed' || currentQuery) ? 'none' : 'flex';
      appCount.textContent = filteredApps.length + ' apps';
      // update chips
      categoryChips.querySelectorAll('.chip').forEach(c => {
        c.classList.toggle('active', c.dataset.category === currentCategory);
      });
    };

    // ---- Debounced search ----
    let searchTimeout;
    searchInput.addEventListener('input', () => {
      clearTimeout(searchTimeout);
      const val = searchInput.value.trim();
      currentQuery = val;
      cancelBtn.classList.toggle('visible', val.length > 0);
      if (val.length > 0) {
        searchTimeout = setTimeout(() => updateSuggestions(val), 150);
      } else {
        suggestionsEl.classList.remove('show');
      }
      refreshGrid();
    });

    // ---- Suggestions (intelligent) ----
    const updateSuggestions = (query) => {
      if (!query.trim()) { suggestionsEl.classList.remove('show'); return; }
      const q = query.toLowerCase().trim();
      const matches = [];
      const seen = new Set();
      // Categories
      ['Apps', 'Games', 'Arcade', 'Today'].forEach(cat => {
        if (cat.toLowerCase().includes(q) && !seen.has(cat)) {
          matches.push({ text: cat, sub: 'Category', icon: '📂' });
          seen.add(cat);
        }
      });
      // App titles
      apps.forEach(app => {
        if (app.title.toLowerCase().includes(q) && !seen.has(app.title)) {
          matches.push({ text: app.title, sub: 'App', icon: '📱' });
          seen.add(app.title);
        }
      });
      // Authors
      apps.forEach(app => {
        if (app.author && app.author.toLowerCase().includes(q) && !seen.has(app.author)) {
          matches.push({ text: app.author, sub: 'Developer', icon: '👤' });
          seen.add(app.author);
        }
      });
      // Phrases
      const phrases = [
        { trigger: 'travel', text: 'Plan an ocean adventure', sub: 'Suggested' },
        { trigger: 'game', text: 'Games, Apps, Stories and More', sub: 'Top Results' },
        { trigger: 'ocean', text: 'Ocean Adventure', sub: 'Game' },
        { trigger: 'castle', text: 'Castle Dungeon', sub: 'Adventure' },
      ];
      phrases.forEach(p => {
        if (p.trigger.includes(q) || q.includes(p.trigger)) {
          if (!seen.has(p.text)) {
            matches.push({ text: p.text, sub: p.sub, icon: '💡' });
            seen.add(p.text);
          }
        }
      });
      const top = matches.slice(0, 6);
      if (!top.length) { suggestionsEl.classList.remove('show'); return; }
      suggestionsEl.innerHTML = top.map(m => `
        <div class="suggestion-item" data-query="${escapeHtml(m.text)}">
          <span class="icon">${m.icon || '🔍'}</span>
          <span class="text">${escapeHtml(m.text)}</span>
          <span class="sub">${escapeHtml(m.sub)}</span>
        </div>
      `).join('');
      suggestionsEl.classList.add('show');
      suggestionsEl.querySelectorAll('.suggestion-item').forEach(el => {
        el.addEventListener('click', () => {
          const val = el.dataset.query;
          searchInput.value = val;
          currentQuery = val;
          cancelBtn.classList.add('visible');
          suggestionsEl.classList.remove('show');
          refreshGrid();
        });
      });
    };

    // ---- Cancel search ----
    cancelBtn.addEventListener('click', () => {
      searchInput.value = '';
      currentQuery = '';
      cancelBtn.classList.remove('visible');
      suggestionsEl.classList.remove('show');
      refreshGrid();
      searchInput.focus();
    });

    // ---- Category chips ----
    categoryChips.addEventListener('click', (e) => {
      const chip = e.target.closest('.chip');
      if (!chip) return;
      currentCategory = chip.dataset.category;
      currentView = 'featured';
      document.querySelectorAll('.nav button').forEach(b => b.classList.remove('active'));
      document.querySelector('.nav button[data-view="featured"]').classList.add('active');
      refreshGrid();
    });

    // ---- Bottom nav ----
    document.querySelectorAll('.nav button').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.nav button').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        currentView = btn.dataset.view;
        if (currentView === 'installed') currentCategory = 'all';
        refreshGrid();
      });
    });

    // ---- Suggested "See All" ----
    suggestedMore.addEventListener('click', () => {
      searchInput.value = '';
      currentQuery = '';
      cancelBtn.classList.remove('visible');
      suggestionsEl.classList.remove('show');
      currentCategory = 'all';
      currentView = 'featured';
      document.querySelectorAll('.nav button').forEach(b => b.classList.remove('active'));
      document.querySelector('.nav button[data-view="featured"]').classList.add('active');
      refreshGrid();
    });

    // ---- Profile ----
    const updateProfileUI = () => {
      profile = loadProfile();
      if (profile) {
        profileInfo.innerHTML = `
          <div class="name">${escapeHtml(profile.name || 'User')}</div>
          <div class="email">${escapeHtml(profile.email || '')}</div>
        `;
        profileBtn.textContent = (profile.name || 'U').charAt(0).toUpperCase();
        profileBtn.className = 'profile-btn';
        signInBtn.style.display = 'none';
        signOutBtn.style.display = '';
      } else {
        profileInfo.innerHTML = `
          <div class="name">Guest</div>
          <div class="email">Sign in to upload</div>
        `;
        profileBtn.textContent = '👤';
        profileBtn.className = 'profile-btn guest';
        signInBtn.style.display = '';
        signOutBtn.style.display = 'none';
      }
    };

    profileBtn.addEventListener('click', () => dropdown.classList.toggle('show'));
    document.addEventListener('click', (e) => {
      if (!dropdown.contains(e.target) && e.target !== profileBtn) dropdown.classList.remove('show');
    });

    signInBtn.addEventListener('click', () => {
      dropdown.classList.remove('show');
      modalRoot.innerHTML = `
        <div class="modal-backdrop" onclick="if(event.target===this) closeModal()">
          <div class="modal" style="max-width:400px;">
            <h3 style="text-align:center;">Sign in</h3>
            <div style="display:flex;flex-direction:column;gap:12px;margin:20px 0;">
              <button class="btn primary" style="background:#000;color:#fff;padding:12px;font-size:16px;border-radius:14px;display:flex;align-items:center;justify-content:center;gap:10px;border:none;width:100%;">
                <span style="font-size:22px;">🍎</span> Sign in with Apple
              </button>
              <button class="btn" style="background:#fff;color:#000;padding:12px;font-size:16px;border-radius:14px;border:1px solid #ddd;display:flex;align-items:center;justify-content:center;gap:10px;width:100%;">
                <span style="font-size:22px;">G</span> Sign in with Google
              </button>
            </div>
            <div class="muted" style="text-align:center;font-size:13px;">Demo – all data stays on this device</div>
            <button class="btn" style="width:100%;margin-top:12px;background:#e5e5ea;color:var(--label);border:none;padding:10px;border-radius:30px;font-weight:600;" onclick="closeModal()">Cancel</button>
          </div>
        </div>
      `;
      modalRoot.querySelectorAll('.modal button:not([onclick])').forEach(btn => {
        btn.addEventListener('click', () => {
          closeModal();
          const name = prompt('Enter your name (stored locally):', 'Developer');
          if (name) {
            const email = prompt('Enter your email (optional):', '') || '';
            profile = { id: uid('user'), name, email };
            saveProfile(profile);
            updateProfileUI();
            showToast('Signed in as ' + name);
          }
        });
      });
    });

    signOutBtn.addEventListener('click', () => {
      localStorage.removeItem(PROFILE_KEY);
      profile = null;
      updateProfileUI();
      showToast('Signed out');
    });

    // ---- Settings ----
    settingsBtn.addEventListener('click', () => {
      dropdown.classList.remove('show');
      openSettings();
    });
    const openSettings = () => {
      const prefs = loadPrefs();
      modalRoot.innerHTML = `
        <div class="modal-backdrop" onclick="if(event.target===this) closeModal()">
          <div class="modal">
            <h3>Settings</h3>
            <div style="margin:16px 0;">
              <div class="toggle-row">
                <span>Dark Mode</span>
                <div class="toggle ${prefs.darkMode ? 'active' : ''}" id="darkToggle"></div>
              </div>
              <div class="toggle-row">
                <span>Reduce Motion</span>
                <div class="toggle ${prefs.reduceMotion ? 'active' : ''}" id="motionToggle"></div>
              </div>
              <div class="toggle-row">
                <span>Allow Analytics (privacy)</span>
                <div class="toggle ${prefs.allowAnalytics ? 'active' : ''}" id="analyticsToggle"></div>
              </div>
            </div>
            <div style="display:flex;justify-content:space-between;border-top:1px solid var(--border);padding-top:12px;">
              <span class="muted">Preferences saved locally</span>
              <span class="muted">🍍 Pineapple Store</span>
            </div>
            <div style="display:flex;justify-content:flex-end;margin-top:16px;">
              <button class="btn" style="background:#e5e5ea;color:var(--label);border:none;padding:8px 24px;border-radius:30px;font-weight:600;cursor:pointer;" onclick="closeModal()">Close</button>
            </div>
          </div>
        </div>
      `;
      const setupToggle = (id, key) => {
        const el = document.getElementById(id);
        el.addEventListener('click', () => {
          el.classList.toggle('active');
          const val = el.classList.contains('active');
          prefs[key] = val;
          savePrefs(prefs);
          if (key === 'darkMode') document.documentElement.classList.toggle('dark-mode', val);
          if (key === 'reduceMotion') document.body.style.setProperty('--transition-duration', val ? '0s' : '');
        });
      };
      setupToggle('darkToggle', 'darkMode');
      setupToggle('motionToggle', 'reduceMotion');
      setupToggle('analyticsToggle', 'allowAnalytics');
    };

    // ---- Developer upload ----
    developerBtn.addEventListener('click', () => {
      dropdown.classList.remove('show');
      const p = loadProfile();
      if (!p) {
        if (!confirm('You must sign in to upload. Sign in now?')) return;
        signInBtn.click();
        return;
      }
      openUploadModal();
    });
    const openUploadModal = () => {
      modalRoot.innerHTML = `
        <div class="modal-backdrop" onclick="if(event.target===this) closeModal()">
          <div class="modal">
            <h3>Upload New App</h3>
            <form id="uploadForm">
              <div class="form-group">
                <label>App Title *</label>
                <input type="text" name="title" required />
              </div>
              <div class="form-group">
                <label>Author / Developer</label>
                <input type="text" name="author" />
              </div>
              <div class="form-group">
                <label>Description</label>
                <textarea name="description" rows="3"></textarea>
              </div>
              <div class="form-group">
                <label>Category</label>
                <select name="category">
                  <option value="Apps">Apps</option>
                  <option value="Games">Games</option>
                  <option value="Arcade">Arcade</option>
                  <option value="Today">Today</option>
                </select>
              </div>
              <div class="form-group">
                <label>Icon / Cover (image)</label>
                <input type="file" name="image" accept="image/*" />
              </div>
              <div class="form-group">
                <label>APK / Package (optional)</label>
                <input type="file" name="apk" accept=".apk,.zip,.mlapp,.mltbx" />
                <div class="muted" style="font-size:13px;margin-top:4px;">Files up to 2MB are stored as base64.</div>
              </div>
              <div class="form-group">
                <label>Download Link (URL) – optional</label>
                <input type="url" name="link" placeholder="https://example.com/app.apk" />
              </div>
              <div class="actions">
                <button type="button" class="btn-secondary" onclick="closeModal()">Cancel</button>
                <button type="submit" class="btn-primary">Upload</button>
              </div>
            </form>
          </div>
        </div>
      `;
      document.getElementById('uploadForm').addEventListener('submit', handleUpload);
    };
    const handleUpload = async (e) => {
      e.preventDefault();
      const form = e.target;
      const fd = new FormData(form);
      const title = fd.get('title') || 'Untitled';
      const author = fd.get('author') || 'Unknown';
      const description = fd.get('description') || '';
      const category = fd.get('category') || 'Apps';
      const link = fd.get('link') || '';
      const imageFile = fd.get('image');
      const apkFile = fd.get('apk');

      const readFile = (file) => new Promise((resolve) => {
        if (!file || file.size === 0) return resolve(null);
        const r = new FileReader();
        r.onload = () => resolve(r.result);
        r.onerror = () => resolve(null);
        r.readAsDataURL(file);
      });

      const imageData = await readFile(imageFile);
      let apkData = null;
      if (apkFile && apkFile.size > 0) {
        if (apkFile.size <= 2 * 1024 * 1024) {
          apkData = await readFile(apkFile);
        } else {
          apkData = { name: apkFile.name, size: apkFile.size };
        }
      }

      const newApp = {
        id: uid('u'),
        title,
        author,
        description,
        category,
        rating: null,
        image: imageData || 'https://picsum.photos/seed/' + encodeURIComponent(title) + '/400/400',
        link,
        apk: apkData,
        createdAt: Date.now()
      };
      apps.unshift(newApp);
      saveApps(apps);
      closeModal();
      refreshGrid();
      showToast(`"${title}" uploaded!`);
    };

    // ---- Fetch from Web (intelligent import) ----
    fetchBtn.addEventListener('click', () => {
      dropdown.classList.remove('show');
      modalRoot.innerHTML = `
        <div class="modal-backdrop" onclick="if(event.target===this) closeModal()">
          <div class="modal">
            <h3>Import Apps from Web</h3>
            <p class="muted">Paste a URL to a JSON feed (or use the default sample).</p>
            <div class="form-group">
              <label>JSON URL</label>
              <input type="url" id="feedUrl" value="https://gist.githubusercontent.com/example/raw/demo-apps.json" />
            </div>
            <div class="actions">
              <button class="btn-secondary" onclick="closeModal()">Cancel</button>
              <button class="btn-primary" id="fetchFeedBtn">Fetch & Import</button>
            </div>
          </div>
        </div>
      `;
      document.getElementById('fetchFeedBtn').addEventListener('click', async () => {
        const url = document.getElementById('feedUrl').value.trim();
        if (!url) { showToast('Please enter a URL'); return; }
        try {
          const resp = await fetch(url);
          if (!resp.ok) throw new Error('HTTP ' + resp.status);
          const data = await resp.json();
          if (!Array.isArray(data)) throw new Error('Invalid format: expected array');
          // Merge: add new apps, avoid duplicates by title (or id if present)
          let imported = 0;
          data.forEach(item => {
            if (item.title && !apps.some(a => a.title === item.title)) {
              const newApp = {
                id: uid('import'),
                title: item.title,
                description: item.description || '',
                author: item.author || 'Unknown',
                rating: item.rating || null,
                image: item.image || 'https://picsum.photos/seed/' + encodeURIComponent(item.title) + '/400/400',
                category: item.category || 'Apps',
                link: item.link || '',
                apk: item.apk || null,
              };
              apps.push(newApp);
              imported++;
            }
          });
          if (imported === 0) showToast('No new apps found to import');
          else {
            saveApps(apps);
            closeModal();
            refreshGrid();
            showToast(`Imported ${imported} new app(s)!`);
          }
        } catch (err) {
          showToast('Error fetching: ' + err.message);
        }
      });
    });

    // ---- Donate ----
    donateBtn.addEventListener('click', () => {
      window.open('https://www.paypal.com/donate/?hosted_button_id=EXAMPLE', '_blank');
    });

    // ---- Load more ----
    loadMoreBtn.addEventListener('click', renderPage);

    // ---- Init ----
    filteredApps = filterApps('', 'all', 'featured');
    renderHero();
    renderPage(true);
    renderSuggested();
    updateProfileUI();
    if (apps.length && installed.has(apps[0].id)) {
      heroAction.textContent = 'Open';
      heroAction.dataset.action = 'open';
    }
    // Close modal on Escape
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') closeModal();
    });

    console.log('🍍 Pineapple Store ready!');
  </script>
</body>
</html>
