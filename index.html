
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OkFeel Studio Pro</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Comic+Neue:wght@400;700&family=Playfair+Display:wght@400;700&family=Roboto+Mono:wght@400;700&display=swap');
        
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #f8f9fa; overflow-x: hidden; }
        
        .header {
            background: white; border-bottom: 1px solid #dadce0; padding: 12px 20px;
            display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 100;
        }
        .logo-section { display: flex; align-items: center; gap: 16px; }
        .logo { font-size: 22px; font-weight: 600; color: #1a73e8; display: flex; align-items: center; gap: 8px; }
        .doc-name-editor {
            font-size: 18px; font-weight: 500; color: #202124; border: none;
            background: transparent; outline: none; padding: 4px 8px; border-radius: 4px;
            min-width: 200px;
        }
        .doc-name-editor:hover { background: #f1f3f4; }
        .doc-name-editor:focus { background: white; box-shadow: 0 0 0 2px #1a73e8; }
        
        .header-buttons { display: flex; gap: 8px; align-items: center; }
        .save-status {
            font-size: 13px; color: #137333; font-weight: 500;
            opacity: 0; transition: opacity 0.3s; margin-right: 8px;
        }
        .save-status.show { opacity: 1; }
        .save-status.saving { color: #5f6368; }
        
        .btn {
            padding: 8px 16px; border: none; border-radius: 4px; cursor: pointer;
            font-size: 13px; font-weight: 500; display: flex; align-items: center; gap: 6px;
        }
        .btn-primary { background: #1a73e8; color: white; }
        .btn-primary:hover { background: #1765cc; }
        .btn-outline { background: transparent; border: 1px solid #dadce0; color: #202124; }
        .btn-outline:hover { background: #f8f9fa; }
        .btn-dark { background: #202124; color: white; }
        .btn-dark:hover { background: #000000; }
        .btn-print { background: #34a853; color: white; }
        .btn-print:hover { background: #2d9246; }

        .toolbar {
            background: white; border-bottom: 1px solid #dadce0; padding: 6px 20px;
            display: flex; gap: 4px; flex-wrap: wrap; align-items: center; position: sticky; top: 69px; z-index: 99;
        }
        .toolbar-group { display: flex; gap: 2px; padding-right: 8px; border-right: 1px solid #dadce0; }
        .toolbar button, .toolbar select {
            padding: 5px 8px; border: 1px solid transparent; background: transparent;
            border-radius: 4px; cursor: pointer; font-size: 12px;
        }
        .toolbar button:hover, .toolbar select:hover { background: #e8f0fe; }
        .toolbar button.active { background: #1a73e8; color: white; }

        .quick-actions {
            background: #e8f0fe; padding: 6px 20px; display: flex; gap: 6px; flex-wrap: wrap;
            border-bottom: 1px solid #dadce0; position: sticky; top: 125px; z-index: 98;
        }
        .quick-btn {
            padding: 5px 12px; background: white; border: 1px solid #dadce0; border-radius: 16px;
            cursor: pointer; font-size: 12px; display: flex; align-items: center; gap: 4px;
        }
        .quick-btn:hover { background: #1a73e8; color: white; }

        .main { display: flex; min-height: calc(100vh - 160px); }
        .sidebar {
            width: 300px; background: white; border-right: 1px solid #dadce0;
            padding: 20px; overflow-y: auto; position: sticky; top: 160px; height: calc(100vh - 160px);
        }
        .section { margin-bottom: 24px; padding-bottom: 20px; border-bottom: 1px solid #f1f3f4; }
        .section-title { font-size: 11px; font-weight: 600; color: #5f6368; text-transform: uppercase; margin-bottom: 12px; }
        
        .editor-area { 
            flex: 1; 
            padding: 20px; 
            overflow-y: auto; 
            background: #f8f9fa;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 24px;
        }
        
        .pages-container {
            width: 100%;
            max-width: 900px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 24px;
            padding-bottom: 40px;
        }
        
        .page-wrapper {
            width: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            position: relative;
        }
        
        .page-label {
            margin-bottom: 8px;
            font-size: 12px;
            color: #5f6368;
            font-weight: 500;
        }
        
        /* A4 Page Styles - using mm for accurate print sizing */
        .page {
            background: white; 
            width: 210mm;
            min-height: 297mm;
            padding: 20mm;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1); 
            position: relative;
            transition: all 0.3s;
            margin: 0 auto;
        }
        
        .page.landscape {
            width: 297mm;
            min-height: 210mm;
        }
        
        .page.a5 {
            width: 148mm;
            min-height: 210mm;
        }
        
        .page.a5.landscape {
            width: 210mm;
            min-height: 148mm;
        }
        
        .page.letter {
            width: 215.9mm;
            min-height: 279.4mm;
        }
        
        .page.letter.landscape {
            width: 279.4mm;
            min-height: 215.9mm;
        }
        
        .editor {
            width: 100%; 
            min-height: calc(297mm - 40mm); 
            outline: none; 
            font-size: 11pt; 
            line-height: 1.6;
        }
        .editor img, .editor video { max-width: 100%; border-radius: 4px; margin: 10px 0; }
        .editor table { border-collapse: collapse; width: 100%; margin: 16px 0; }
        .editor td, .editor th { border: 1px solid #ddd; padding: 8px; }
        .editor blockquote {
            border-left: 4px solid #1a73e8; margin: 20px 0; padding: 16px 20px;
            background: #f8f9fa; font-style: italic; color: #5f6368;
        }
        .editor pre {
            background: #f5f5f5; padding: 16px; border-radius: 4px; overflow-x: auto;
            font-family: 'Courier New', monospace; margin: 16px 0;
        }

        .modal {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.5); z-index: 1000; align-items: center; justify-content: center;
        }
        .modal.active { display: flex; }
        .modal-content {
            background: white; border-radius: 8px; padding: 24px; min-width: 400px;
            max-width: 90%; max-height: 80vh; overflow-y: auto;
        }
        .modal-header { display: flex; justify-content: space-between; margin-bottom: 20px; }
        .modal-close { background: none; border: none; font-size: 24px; cursor: pointer; }
        
        .doc-list { display: grid; gap: 8px; }
        .doc-item {
            padding: 12px; border: 1px solid #dadce0; border-radius: 6px; cursor: pointer;
            display: flex; justify-content: space-between; align-items: center;
        }
        .doc-item:hover { background: #f8f9fa; border-color: #1a73e8; }
        
        .image-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; max-height: 300px; overflow-y: auto; }
        .image-item {
            aspect-ratio: 1; border-radius: 4px; overflow: hidden; cursor: pointer;
            border: 2px solid transparent; position: relative;
        }
        .image-item:hover { border-color: #1a73e8; transform: scale(1.05); }
        .image-item img { width: 100%; height: 100%; object-fit: cover; }
        
        .download-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-top: 16px; }
        .download-option {
            padding: 16px; border: 2px solid #dadce0; border-radius: 8px; cursor: pointer;
            text-align: center; transition: all 0.2s;
        }
        .download-option:hover { border-color: #202124; background: #f8f9fa; transform: translateY(-2px); }
        .download-icon { font-size: 32px; margin-bottom: 8px; }
        .download-name { font-weight: 600; margin-bottom: 4px; }
        .download-desc { font-size: 12px; color: #5f6368; }
        
        .emoji-grid {
            display: grid; grid-template-columns: repeat(8, 1fr); gap: 8px;
            max-height: 400px; overflow-y: auto; padding: 8px;
        }
        .emoji-item {
            font-size: 24px; padding: 8px; cursor: pointer; border-radius: 4px;
            text-align: center; transition: background 0.2s;
        }
        .emoji-item:hover { background: #f1f3f4; transform: scale(1.2); }
        
        .web-mode {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: white; z-index: 2000; flex-direction: column;
        }
        .web-mode.active { display: flex; }
        .web-header {
            background: linear-gradient(135deg, #202124, #000000); color: white;
            padding: 16px 24px; display: flex; justify-content: space-between; align-items: center;
        }
        .web-content { flex: 1; display: flex; overflow: hidden; }
        .web-editor-panel {
            flex: 1; padding: 20px; border-right: 1px solid #dadce0; overflow-y: auto;
        }
        .web-preview-panel {
            flex: 1; padding: 20px; overflow-y: auto; background: #f8f9fa;
        }
        .web-editor {
            width: 100%; height: calc(100vh - 200px); border: 1px solid #dadce0; border-radius: 4px;
            padding: 16px; font-family: 'Courier New', monospace; font-size: 13px; resize: none;
        }
        .web-preview {
            width: 100%; min-height: 600px; background: white; border: 1px solid #dadce0;
            border-radius: 4px; padding: 20px;
        }
        
        .notification {
            position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%);
            background: #202124; color: white; padding: 12px 24px; border-radius: 6px;
            opacity: 0; transition: opacity 0.3s; z-index: 4000;
        }
        .notification.show { opacity: 1; }
        
        .shape-selector { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
        .shape-option {
            aspect-ratio: 1; border: 2px solid #dadce0; border-radius: 8px; cursor: pointer;
            display: flex; align-items: center; justify-content: center; font-size: 24px;
        }
        .shape-option:hover { border-color: #202124; background: #f8f9fa; }
        
        input[type="text"], input[type="number"], input[type="color"], select, textarea {
            width: 100%; padding: 8px; border: 1px solid #dadce0; border-radius: 4px;
            margin-bottom: 8px; font-size: 13px;
        }

        /* PRINT STYLES */
        @media print {
            @page {
                size: A4;
                margin: 0;
            }
            
            body {
                background: white;
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
            }
            
            .header, .toolbar, .quick-actions, .sidebar, .notification, .modal, .web-mode {
                display: none !important;
            }
            
            .main {
                display: block;
                min-height: auto;
            }
            
            .editor-area {
                padding: 0;
                background: white;
                display: block;
            }
            
            .pages-container {
                max-width: none;
                gap: 0;
            }
            
            .page-wrapper {
                page-break-after: always;
                break-after: page;
            }
            
            .page {
                box-shadow: none;
                margin: 0;
                padding: 20mm;
                width: 210mm;
                min-height: 297mm;
                page-break-inside: avoid;
            }
            
            .page:last-child {
                page-break-after: auto;
                break-after: auto;
            }
            
            .page-label {
                display: none;
            }
            
            .editor {
                min-height: auto;
                overflow: visible;
            }
            
            .editor img, .editor video {
                max-width: 100%;
                page-break-inside: avoid;
            }
            
            .editor table {
                page-break-inside: auto;
            }
            
            .editor tr {
                page-break-inside: avoid;
                page-break-after: auto;
            }
        }

        @media screen and (max-width: 1200px) {
            .page {
                transform: scale(0.8);
                transform-origin: top center;
            }
        }
    </style>
</head>
<body>

<div class="header">
    <div class="logo-section">
        <div class="logo">📄 OkFeel Studio Pro</div>
        <input type="text" class="doc-name-editor" id="headerDocName" value="" onchange="updateDocName()" title="Klikni a přejmenuj, nebo stiskni Enter" onkeypress="if(event.key==='Enter') this.blur()">
    </div>
    <div class="header-buttons">
        <span class="save-status" id="saveStatus">✓ Uloženo</span>
        <button class="btn btn-outline" onclick="newDoc()">📝 Nový</button>
        <button class="btn btn-outline" onclick="showDocs()">📁 Otevřít</button>
        <button class="btn btn-print" onclick="printDocument()">🖨️ Tisk</button>
        <button class="btn btn-dark" onclick="openDownloadModal()">⬇ Stáhnout</button>
        <button class="btn btn-outline" onclick="deleteCurrentDoc()" style="color:#ea4335;border-color:#ea4335;">🗑 Smazat</button>
    </div>
</div>

<div class="toolbar">
    <div class="toolbar-group">
        <select id="font" onchange="fmt('fontName',this.value)">
            <option value="Arial">Arial</option>
            <option value="Times New Roman">Times New Roman</option>
            <option value="Courier New">Courier New</option>
            <option value="Georgia">Georgia</option>
            <option value="Verdana">Verdana</option>
            <option value="Palatino Linotype">Palatino</option>
            <option value="Comic Sans MS">Comic Sans MS</option>
            <option value="Comic Neue">Comic Neue</option>
            <option value="Calibri">Calibri</option>
            <option value="Playfair Display">Playfair Display</option>
            <option value="Roboto Mono">Roboto Mono</option>
            <option value="Impact">Impact</option>
            <option value="Trebuchet MS">Trebuchet MS</option>
        </select>
        <select id="size" onchange="fmt('fontSize',this.value)">
            <option value="3">Normální</option>
            <option value="5">Velké</option>
            <option value="7">Obrovské</option>
        </select>
        <select id="format" onchange="changeFormat(this.value)">
            <option value="">Formát</option>
            <option value="p">Odstavec</option>
            <option value="h1">Nadpis 1</option>
            <option value="h2">Nadpis 2</option>
            <option value="h3">Nadpis 3</option>
            <option value="blockquote">Citace</option>
            <option value="pre">Kód</option>
        </select>
    </div>
    <div class="toolbar-group">
        <button onclick="toggleFormat('bold')" id="btn-bold"><b>B</b></button>
        <button onclick="toggleFormat('italic')" id="btn-italic"><i>I</i></button>
        <button onclick="toggleFormat('underline')" id="btn-underline"><u>U</u></button>
    </div>
    <div class="toolbar-group">
        <button onclick="fmt('justifyLeft')">⬅</button>
        <button onclick="fmt('justifyCenter')">⬆</button>
        <button onclick="fmt('justifyRight')">➡</button>
    </div>
    <div class="toolbar-group">
        <button onclick="insertTable()">📊 Tabulka</button>
        <button onclick="openShapeModal()">⬡ Tvar</button>
        <button onclick="insertVideo()">🎥 Video</button>
        <button onclick="insertImage()">🖼 Obrázek</button>
    </div>
    <div class="toolbar-group">
        <input type="color" onchange="fmt('foreColor',this.value)" style="width:32px;height:28px;">
    </div>
</div>

<div class="quick-actions">
    <button class="quick-btn" onclick="insertDate()">📅 Dnes</button>
    <button class="quick-btn" onclick="insertTime()">⏰ Čas</button>
    <button class="quick-btn" onclick="insertDateTime()">📆 Datum a čas</button>
    <button class="quick-btn" onclick="openEmojiModal()">😊 Emoji</button>
    <button class="quick-btn" onclick="insertLine()">📏 Čára</button>
    <button class="quick-btn" onclick="insertPageBreak()">📄 Konec stránky</button>
</div>

<div class="main">
    <div class="sidebar">
        <div class="section">
            <div class="section-title">📄 Nastavení stránky</div>
            <div class="page-settings">
                <label style="display:block;margin-bottom:8px;">Velikost:
                    <select id="pageSize" onchange="changePageSize()" style="margin-left:4px;width:calc(100% - 60px);">
                        <option value="a4">A4 (210×297mm)</option>
                        <option value="a5">A5 (148×210mm)</option>
                        <option value="letter">Letter (216×279mm)</option>
                    </select>
                </label>
                <label style="display:block;">Orientace:
                    <select id="pageOrientation" onchange="changePageOrientation()" style="margin-left:4px;width:calc(100% - 60px);">
                        <option value="portrait">Na výšku</option>
                        <option value="landscape">Na šířku</option>
                    </select>
                </label>
            </div>
        </div>
        
        <div class="section">
            <div class="section-title">📄 Stránky dokumentu</div>
            <div id="pageList"></div>
            <button class="btn btn-primary" style="width:100%;margin-top:12px;" onclick="addPage()">+ Přidat stránku</button>
        </div>
        
        <div class="section">
            <div class="section-title">🔍 Vyhledat obrázky</div>
            <div style="display:flex;gap:8px;margin-bottom:12px;">
                <input type="text" id="imageSearch" placeholder="Např: příroda, město..." style="margin:0;flex:1;" onkeypress="if(event.key==='Enter') searchImages()">
                <button class="btn btn-primary" onclick="searchImages()" style="padding:8px 12px;">Hledat</button>
            </div>
            <div class="image-grid" id="imageResults">
                <div style="grid-column:1/-1;text-align:center;color:#5f6368;padding:20px;">Zadej hledaný výraz</div>
            </div>
        </div>
        
        <div class="section">
            <div class="section-title">📊 Statistiky</div>
            <div style="font-size:13px;color:#5f6368;">
                Slova: <span id="wordCount">0</span><br>
                Znaky: <span id="charCount">0</span><br>
                Řádky: <span id="lineCount">0</span><br>
                Stránky: <span id="pageCount">1</span>
            </div>
        </div>
        
        <div class="section">
            <div class="section-title">🌐 Tvorba webu</div>
            <button class="btn btn-dark" style="width:100%;" onclick="openWebMode()">✏️ Psát HTML kód</button>
        </div>
    </div>
    
    <div class="editor-area" id="editorArea">
        <div class="pages-container" id="pagesContainer"></div>
    </div>
</div>

<!-- Download Modal -->
<div class="modal" id="downloadModal">
    <div class="modal-content" style="min-width:600px;">
        <div class="modal-header">
            <h2>⬇ Export dokumentu</h2>
            <button class="modal-close" onclick="closeModal('downloadModal')">&times;</button>
        </div>
        <div style="margin-bottom:16px;">
            <label style="font-size:13px;color:#5f6368;">Název souboru:</label>
            <input type="text" id="downloadFileName" value="" style="margin-top:4px;">
        </div>
        <div class="download-grid">
            <div class="download-option" onclick="downloadAs('html')"><div class="download-icon">🌐</div><div class="download-name">HTML</div><div class="download-desc">Webová stránka</div></div>
            <div class="download-option" onclick="downloadAs('txt')"><div class="download-icon">📝</div><div class="download-name">TXT</div><div class="download-desc">Čistý text</div></div>
            <div class="download-option" onclick="downloadAs('jpg')"><div class="download-icon">🖼️</div><div class="download-name">JPG</div><div class="download-desc">Obrázek</div></div>
            <div class="download-option" onclick="downloadAs('png')"><div class="download-icon">📷</div><div class="download-name">PNG</div><div class="download-desc">Obrázek PNG</div></div>
            <div class="download-option" onclick="downloadAs('pdf')"><div class="download-icon">📕</div><div class="download-name">PDF</div><div class="download-desc">PDF dokument</div></div>
            <div class="download-option" onclick="downloadAs('docx')"><div class="download-icon">📘</div><div class="download-name">DOCX</div><div class="download-desc">Microsoft Word</div></div>
            <div class="download-option" onclick="downloadAs('xlsx')"><div class="download-icon">📊</div><div class="download-name">XLSX</div><div class="download-desc">Microsoft Excel</div></div>
            <div class="download-option" onclick="downloadAs('json')"><div class="download-icon">📋</div><div class="download-name">JSON</div><div class="download-desc">Datový formát</div></div>
        </div>
        <div style="margin-top:20px;padding-top:20px;border-top:1px solid #dadce0;">
            <div style="font-size:12px;color:#5f6368;margin-bottom:8px;">Rychlé uložení:</div>
            <button class="btn btn-dark" onclick="quickDownload()" style="width:100%;">💾 Rychle stáhnout (přepsat předchozí)</button>
        </div>
    </div>
</div>

<!-- Docs Modal -->
<div class="modal" id="docsModal">
    <div class="modal-content" style="min-width:600px;">
        <div class="modal-header">
            <h2>📁 Uložené dokumenty</h2>
            <button class="modal-close" onclick="closeModal('docsModal')">&times;</button>
        </div>
        <div class="doc-list" id="docList"></div>
    </div>
</div>

<!-- Shape Modal -->
<div class="modal" id="shapeModal">
    <div class="modal-content">
        <div class="modal-header">
            <h2>⬡ Vyber tvar</h2>
            <button class="modal-close" onclick="closeModal('shapeModal')">&times;</button>
        </div>
        <div class="shape-selector">
            <div class="shape-option" onclick="selectShape('rect')">⬜</div>
            <div class="shape-option" onclick="selectShape('circle')">⭕</div>
            <div class="shape-option" onclick="selectShape('triangle')">🔺</div>
            <div class="shape-option" onclick="selectShape('star')">⭐</div>
            <div class="shape-option" onclick="selectShape('heart')">❤️</div>
            <div class="shape-option" onclick="selectShape('arrow')">➡️</div>
        </div>
        <label style="margin-top:16px;display:block;">Barva</label>
        <input type="color" id="shapeColor" value="#1a73e8">
        <label>Velikost (px)</label>
        <input type="number" id="shapeSize" value="50" min="20" max="200">
        <button class="btn btn-primary" style="width:100%;margin-top:12px;" onclick="insertShapeToDoc()">Vložit</button>
    </div>
</div>

<!-- Emoji Modal -->
<div class="modal" id="emojiModal">
    <div class="modal-content" style="min-width:500px;">
        <div class="modal-header">
            <h2>😊 Vložit emoji</h2>
            <button class="modal-close" onclick="closeModal('emojiModal')">&times;</button>
        </div>
        <div class="emoji-grid" id="emojiGrid"></div>
    </div>
</div>

<!-- Web Mode -->
<div class="web-mode" id="webMode">
    <div class="web-header">
        <div style="font-size:20px;font-weight:600;">🌐 HTML Editor</div>
        <div style="display:flex;gap:12px;">
            <button class="btn btn-outline" style="background:rgba(255,255,255,0.2);color:white;border-color:white;" onclick="previewWeb()">👁 Náhled</button>
            <button class="btn btn-outline" style="background:rgba(255,255,255,0.2);color:white;border-color:white;" onclick="applyWebToDoc()">💾 Použít do dokumentu</button>
            <button class="btn btn-outline" style="background:rgba(255,255,255,0.2);color:white;border-color:white;" onclick="closeWebMode()">✕ Zavřít</button>
        </div>
    </div>
    <div class="web-content">
        <div class="web-editor-panel">
            <h3 style="margin-bottom:12px;">HTML Kód</h3>
            <textarea class="web-editor" id="webEditor" placeholder="<!DOCTYPE html>
<html>
<head>
    <style>
        body { font-family: Arial; max-width: 800px; margin: 0 auto; padding: 40px; }
        h1 { color: #1a73e8; }
    </style>
</head>
<body>
    <h1>Můj Web</h1>
    <p>Vítejte na mé stránce!</p>
</body>
</html>"></textarea>
        </div>
        <div class="web-preview-panel">
            <h3 style="margin-bottom:12px;">Náhled (automatický)</h3>
            <div class="web-preview" id="webPreview"></div>
        </div>
    </div>
</div>

<div class="notification" id="notif">Hotovo!</div>

<script>
let docs = JSON.parse(localStorage.getItem('okfeel_docs')||'[]');
let currentDoc = null;
let selectedShape = 'rect';
let autoSaveTimeout;
let webHTML = '';
let lastDownloadName = '';
let isSaving = false;

const emojis = ['😀','😃','😄','😁','😆','😅','😂','🤣','😊','😇','🙂','🙃','😉','😌','😍','🥰','','😋','😛','😝','😜','','🤨','','😎','🤩','','😒','😞','😔','😟','😕','🙁','☹️','😣','😖','😫','😩','🥺','','😭','😤','😠','😡','','🤯','','💀','️','👻','👽','👾','🤖','😺','😸','😹','😻','😼','😽','','😿','😾','🙈','','🙊','','💌','💘','💝','💖','💗','💓','💞','💕','💟','❣️','💔','❤️','🧡','','💚','💙','💜','🖤','','🤎','','💢','💥','💫','💦','💨','🕳️','💣','💬','️‍️','🗨️','💭','️'];

// Funkce pro generování hezkého názvu s datumem
function generateDocName() {
    const now = new Date();
    const dateStr = now.toLocaleDateString('cs-CZ').replace(/\./g, '-').replace(/ /g, '');
    const timeStr = now.toTimeString().slice(0,5).replace(':','');
    return `Dokument ${dateStr}_${timeStr}`;
}

function init() {
    if (docs.length > 0) {
        loadDoc(docs[0].id);
    } else {
        newDoc();
    }
    initEmojiGrid();
    updatePageSettings();
    renderPages();
    updateStats();
}

function initEmojiGrid() {
    const grid = document.getElementById('emojiGrid');
    emojis.forEach(emoji => {
        const div = document.createElement('div');
        div.className = 'emoji-item';
        div.textContent = emoji;
        div.onclick = () => insertEmoji(emoji);
        grid.appendChild(div);
    });
}

function newDoc() {
    currentDoc = {
        id: Date.now(),
        name: generateDocName(),
        pages: [{ content: '' }],
        modified: new Date().toISOString(),
        pageSize: 'a4',
        orientation: 'portrait'
    };
    document.getElementById('headerDocName').value = currentDoc.name;
    document.getElementById('headerDocName').select(); // Auto-select pro snadné přejmenování
    renderPages();
    updatePageSettings();
    updateStats();
    showNotification('✨ Nový dokument vytvořen – přejmenuj dle libosti!');
    updateSaveStatus('saved');
}

function saveDoc() {
    if (isSaving || !currentDoc) return;
    isSaving = true;
    
    updateSaveStatus('saving');
    
    const editors = document.querySelectorAll('.editor');
    editors.forEach((editor, index) => {
        if (currentDoc.pages[index]) {
            currentDoc.pages[index].content = editor.innerHTML;
        }
    });
    
    currentDoc.modified = new Date().toISOString();
    
    const idx = docs.findIndex(d => d.id === currentDoc.id);
    if (idx >= 0) docs[idx] = currentDoc;
    else docs.push(currentDoc);
    
    localStorage.setItem('okfeel_docs', JSON.stringify(docs));
    
    setTimeout(() => {
        isSaving = false;
        updateSaveStatus('saved');
    }, 300);
}

function updateSaveStatus(status) {
    const statusEl = document.getElementById('saveStatus');
    if (status === 'saving') {
        statusEl.textContent = 'Ukládání...';
        statusEl.classList.add('show', 'saving');
    } else if (status === 'saved') {
        statusEl.textContent = '✓ Uloženo';
        statusEl.classList.add('show');
        statusEl.classList.remove('saving');
        setTimeout(() => {
            statusEl.classList.remove('show');
        }, 2000);
    }
}

function autoSave() {
    clearTimeout(autoSaveTimeout);
    autoSaveTimeout = setTimeout(() => {
        saveDoc();
    }, 1000);
}

function loadDoc(id) {
    currentDoc = docs.find(d => d.id === id);
    if (!currentDoc) return;
    
    document.getElementById('headerDocName').value = currentDoc.name;
    renderPages();
    updatePageSettings();
    updateStats();
    closeModal('docsModal');
    showNotification('📄 Dokument načten');
}

function updateDocName() {
    const newName = document.getElementById('headerDocName').value.trim();
    currentDoc.name = newName || generateDocName();
    saveDoc();
    showNotification('✏️ Název aktualizován');
}

function updatePageSettings() {
    document.getElementById('pageSize').value = currentDoc.pageSize || 'a4';
    document.getElementById('pageOrientation').value = currentDoc.orientation || 'portrait';
    applyPageSettings();
}

function changePageSize() {
    currentDoc.pageSize = document.getElementById('pageSize').value;
    applyPageSettings();
    saveDoc();
}

function changePageOrientation() {
    currentDoc.orientation = document.getElementById('pageOrientation').value;
    applyPageSettings();
    saveDoc();
}

function applyPageSettings() {
    const pages = document.querySelectorAll('.page');
    pages.forEach(page => {
        page.className = 'page';
        if (currentDoc.pageSize === 'a5') page.classList.add('a5');
        else if (currentDoc.pageSize === 'letter') page.classList.add('letter');
        if (currentDoc.orientation === 'landscape') page.classList.add('landscape');
    });
    
    const editors = document.querySelectorAll('.editor');
    editors.forEach(editor => {
        if (currentDoc.pageSize === 'a5') {
            editor.style.minHeight = currentDoc.orientation === 'landscape' ? 'calc(148mm - 40mm)' : 'calc(210mm - 40mm)';
        } else if (currentDoc.pageSize === 'letter') {
            editor.style.minHeight = currentDoc.orientation === 'landscape' ? 'calc(215.9mm - 40mm)' : 'calc(279.4mm - 40mm)';
        } else {
            editor.style.minHeight = currentDoc.orientation === 'landscape' ? 'calc(210mm - 40mm)' : 'calc(297mm - 40mm)';
        }
    });
}

function renderPages() {
    const container = document.getElementById('pagesContainer');
    container.innerHTML = '';
    
    currentDoc.pages.forEach((page, index) => {
        const wrapper = document.createElement('div');
        wrapper.className = 'page-wrapper';
        wrapper.dataset.pageIndex = index;
        
        const label = document.createElement('div');
        label.className = 'page-label';
        label.textContent = `Strana ${index + 1}`;
        
        const pageDiv = document.createElement('div');
        pageDiv.className = 'page';
        
        if (currentDoc.pageSize === 'a5') pageDiv.classList.add('a5');
        else if (currentDoc.pageSize === 'letter') pageDiv.classList.add('letter');
        if (currentDoc.orientation === 'landscape') pageDiv.classList.add('landscape');
        
        const editor = document.createElement('div');
        editor.className = 'editor';
        editor.contentEditable = 'true';
        editor.innerHTML = page.content || '';
        editor.addEventListener('input', () => {
            autoSave();
            updateStats();
        });
        
        pageDiv.appendChild(editor);
        wrapper.appendChild(label);
        wrapper.appendChild(pageDiv);
        container.appendChild(wrapper);
    });
    
    document.getElementById('pageCount').textContent = currentDoc.pages.length;
    renderPageList();
}

function renderPageList() {
    const list = document.getElementById('pageList');
    list.innerHTML = '';
    
    currentDoc.pages.forEach((_, i) => {
        const div = document.createElement('div');
        div.style.cssText = 'padding:8px;background:#f8f9fa;border-radius:4px;margin-bottom:4px;cursor:pointer;font-size:13px;display:flex;justify-content:space-between;align-items:center;';
        div.innerHTML = `
            <span>Strana ${i + 1}</span>
            ${currentDoc.pages.length > 1 ? `<span onclick="event.stopPropagation();removePage(${i})" style="color:#ea4335;cursor:pointer;">×</span>` : ''}
        `;
        div.onclick = () => scrollToPage(i);
        list.appendChild(div);
    });
}

function scrollToPage(index) {
    const wrappers = document.querySelectorAll('.page-wrapper');
    if (wrappers[index]) {
        wrappers[index].scrollIntoView({ behavior: 'smooth', block: 'center' });
    }
}

function addPage() {
    currentDoc.pages.push({ content: '' });
    renderPages();
    saveDoc();
    
    setTimeout(() => {
        const wrappers = document.querySelectorAll('.page-wrapper');
        const lastIndex = wrappers.length - 1;
        if (wrappers[lastIndex]) {
            wrappers[lastIndex].scrollIntoView({ behavior: 'smooth', block: 'center' });
            const editor = wrappers[lastIndex].querySelector('.editor');
            if (editor) editor.focus();
        }
    }, 100);
    
    showNotification('📄 Stránka přidána');
}

function removePage(index) {
    if (currentDoc.pages.length <= 1) {
        showNotification('⚠️ Dokument musí mít alespoň jednu stránku');
        return;
    }
    if (!confirm(`Smazat stránku ${index + 1}?`)) return;
    
    currentDoc.pages.splice(index, 1);
    renderPages();
    saveDoc();
    showNotification('🗑️ Stránka smazána');
}

function deleteCurrentDoc() {
    if (!confirm('Opravdu chcete smazat tento dokument?')) return;
    docs = docs.filter(d => d.id !== currentDoc.id);
    localStorage.setItem('okfeel_docs', JSON.stringify(docs));
    newDoc();
    showNotification('🗑️ Dokument smazán');
}

function printDocument() {
    saveDoc();
    setTimeout(() => {
        window.print();
    }, 500);
}

function fmt(cmd, val = null) {
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand(cmd, false, val);
    }
}

function getFocusedEditor() {
    const editors = document.querySelectorAll('.editor');
    for (let editor of editors) {
        if (editor.contains(document.activeElement) || editor === document.activeElement) {
            return editor;
        }
    }
    return editors[0];
}

function toggleFormat(cmd) {
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand(cmd, false, null);
    }
}

function changeFormat(format) {
    if (!format) return;
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand('formatBlock', false, format);
    }
}

function insertTable() {
    const rows = parseInt(prompt('Počet řádků:', '3')) || 3;
    const cols = parseInt(prompt('Počet sloupců:', '3')) || 3;
    
    let html = '<table><tbody>';
    for (let i = 0; i < rows; i++) {
        html += '<tr>';
        for (let j = 0; j < cols; j++) {
            html += '<td>Buňka</td>';
        }
        html += '</tr>';
    }
    html += '</tbody></table>';
    
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand('insertHTML', false, html);
    }
}

function openShapeModal() {
    document.getElementById('shapeModal').classList.add('active');
}

function selectShape(type) {
    selectedShape = type;
    document.querySelectorAll('.shape-option').forEach(el => el.style.borderColor = '#dadce0');
    event.target.style.borderColor = '#202124';
}

function insertShapeToDoc() {
    const color = document.getElementById('shapeColor').value;
    const size = parseInt(document.getElementById('shapeSize').value);
    
    let svg = '';
    switch(selectedShape) {
        case 'rect': svg = `<svg width="${size}" height="${size}"><rect width="${size}" height="${size}" fill="${color}" rx="4"/></svg>`; break;
        case 'circle': svg = `<svg width="${size}" height="${size}"><circle cx="${size/2}" cy="${size/2}" r="${size/2}" fill="${color}"/></svg>`; break;
        case 'triangle': svg = `<svg width="${size}" height="${size}"><polygon points="${size/2},0 ${size},${size} 0,${size}" fill="${color}"/></svg>`; break;
        case 'star': svg = `<svg width="${size}" height="${size}"><polygon points="${size/2},0 ${size*0.6},${size*0.4} ${size},${size*0.4} ${size*0.65},${size*0.7} ${size/2},${size} ${size*0.35},${size*0.7} 0,${size*0.4} ${size*0.4},${size*0.4}" fill="${color}"/></svg>`; break;
        case 'heart': svg = `<svg width="${size}" height="${size}"><path d="M${size/2},${size*0.8} C${size*0.1},${size*0.5} 0,${size*0.3} ${size*0.25},${size*0.1} C${size*0.4},0 ${size/2},${size*0.2} ${size/2},${size*0.2} C${size/2},${size*0.2} ${size*0.6},0 ${size*0.75},${size*0.1} C${size},${size*0.3} ${size*0.9},${size*0.5} ${size/2},${size*0.8} Z" fill="${color}"/></svg>`; break;
        case 'arrow': svg = `<svg width="${size}" height="${size/2}"><polygon points="0,0 ${size},${size/4} 0,${size/2}" fill="${color}"/></svg>`; break;
    }
    
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand('insertHTML', false, `<span class="shape">${svg}</span>`);
    }
    closeModal('shapeModal');
}

function openEmojiModal() {
    document.getElementById('emojiModal').classList.add('active');
}

function insertEmoji(emoji) {
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand('insertText', false, emoji);
    }
    closeModal('emojiModal');
}

function insertVideo() {
    const url = prompt('Zadej URL videa (YouTube nebo MP4):');
    if (url) {
        let html = '';
        if (url.includes('youtube.com') || url.includes('youtu.be')) {
            const videoId = url.split('v=')[1] || url.split('/').pop();
            html = `<iframe width="560" height="315" src="https://www.youtube.com/embed/${videoId}" frameborder="0" allowfullscreen style="max-width:100%"></iframe>`;
        } else {
            html = `<video controls style="max-width:100%"><source src="${url}"></video>`;
        }
        
        const editor = getFocusedEditor();
        if (editor) {
            editor.focus();
            document.execCommand('insertHTML', false, html);
        }
    }
}

function insertImage() {
    const input = document.createElement('input');
    input.type = 'file';
    input.accept = 'image/*';
    input.onchange = e => {
        const reader = new FileReader();
        reader.onload = ev => {
            const editor = getFocusedEditor();
            if (editor) {
                editor.focus();
                document.execCommand('insertImage', false, ev.target.result);
                showNotification('🖼️ Obrázek vložen');
            }
        };
        reader.readAsDataURL(e.target.files[0]);
    };
    input.click();
}

function insertDate() {
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand('insertText', false, new Date().toLocaleDateString('cs-CZ'));
    }
}

function insertTime() {
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand('insertText', false, new Date().toLocaleTimeString('cs-CZ'));
    }
}

function insertDateTime() {
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand('insertText', false, new Date().toLocaleString('cs-CZ'));
    }
}

function insertLine() {
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand('insertHTML', false, '<hr style="margin:20px 0;border:none;border-top:2px solid #e0e0e0">');
    }
}

function insertPageBreak() {
    const editor = getFocusedEditor();
    if (editor) {
        editor.focus();
        document.execCommand('insertHTML', false, '<div style="page-break-after:always;height:0"></div>');
    }
}

async function searchImages() {
    const query = document.getElementById('imageSearch').value.trim();
    if (!query) { 
        showNotification('Zadej hledaný výraz'); 
        return; 
    }
    
    const resultsDiv = document.getElementById('imageResults');
    resultsDiv.innerHTML = '<div style="grid-column:1/-1;text-align:center;padding:20px;">🔍 Hledám...</div>';
    
    try {
        const keywords = query.toLowerCase().split(',').map(k => k.trim());
        const images = [];
        
        for (let i = 0; i < 8; i++) {
            const keyword = keywords[i % keywords.length] || query;
            const randomId = Math.floor(Math.random() * 10000);
            images.push({
                url: `https://picsum.photos/seed/${encodeURIComponent(keyword)}${randomId}/400/400`,
                alt: keyword
            });
        }
        
        resultsDiv.innerHTML = '';
        
        images.forEach((img, index) => {
            const div = document.createElement('div');
            div.className = 'image-item';
            
            const imageEl = new Image();
            imageEl.src = img.url;
            imageEl.alt = img.alt;
            imageEl.loading = 'lazy';
            
            div.appendChild(imageEl);
            div.onclick = () => { 
                const editor = getFocusedEditor();
                if (editor) {
                    editor.focus();
                    document.execCommand('insertImage', false, img.url);
                    showNotification('🖼️ Obrázek vložen');
                }
            };
            resultsDiv.appendChild(div);
        });
        
    } catch (error) {
        resultsDiv.innerHTML = '<div style="grid-column:1/-1;text-align:center;color:#ea4335;padding:20px;">Chyba při hledání. Zkuste znovu.</div>';
    }
}

function updateStats() {
    let totalWords = 0;
    let totalChars = 0;
    let totalLines = 0;
    
    const editors = document.querySelectorAll('.editor');
    editors.forEach(editor => {
        const text = editor.innerText || '';
        const words = text.trim().split(/\s+/).filter(w => w.length > 0);
        totalWords += words.length;
        totalChars += text.length;
        totalLines += text.split('\n').length;
    });
    
    document.getElementById('wordCount').textContent = totalWords;
    document.getElementById('charCount').textContent = totalChars;
    document.getElementById('lineCount').textContent = totalLines;
    document.getElementById('pageCount').textContent = currentDoc.pages.length;
}

function showDocs() {
    const list = document.getElementById('docList');
    list.innerHTML = '';
    docs.forEach(doc => {
        const div = document.createElement('div');
        div.className = 'doc-item';
        div.innerHTML = `
            <div>
                <div style="font-weight:500;margin-bottom:4px;">${doc.name}</div>
                <div style="font-size:12px;color:#5f6368;">${new Date(doc.modified).toLocaleString('cs-CZ')} • ${doc.pages.length} stran</div>
            </div>
            <button class="btn" style="background:#ea4335;color:white;" onclick="event.stopPropagation();deleteDoc(${doc.id})">🗑</button>
        `;
        div.onclick = () => loadDoc(doc.id);
        list.appendChild(div);
    });
    document.getElementById('docsModal').classList.add('active');
}

function deleteDoc(id) {
    if (!confirm('Smazat dokument?')) return;
    docs = docs.filter(d => d.id !== id);
    localStorage.setItem('okfeel_docs', JSON.stringify(docs));
    showDocs();
}

function openDownloadModal() {
    document.getElementById('downloadFileName').value = currentDoc.name.replace(/\s+/g, '_') || 'dokument';
    document.getElementById('downloadModal').classList.add('active');
}

function quickDownload() {
    const filename = lastDownloadName || (currentDoc.name.replace(/\s+/g, '_') || 'dokument');
    downloadFileWithNativeDialog(filename, 'html');
    closeModal('downloadModal');
    showNotification('📥 Soubor stažen');
}

async function downloadAs(format) {
    const filename = document.getElementById('downloadFileName').value.trim() || 'dokument';
    lastDownloadName = filename;
    
    saveDoc();
    
    const fullContent = currentDoc.pages.map((p, i) => `
        <div style="${i>0?'margin-top:40px;page-break-before:always;':''}">
            ${p.content}
        </div>
    `).join('');
    
    switch(format) {
        case 'html':
            const html = `<!DOCTYPE html><html><head><meta charset="UTF-8"><title>${currentDoc.name}</title>
            <style>body{font-family:Arial,sans-serif;max-width:800px;margin:50px auto;padding:20px;line-height:1.6}
            h1{color:#1a73e8}img,video{max-width:100%}table{border-collapse:collapse;width:100%}td,th{border:1px solid #ddd;padding:8px}</style>
            </head><body>${fullContent}</body></html>`;
            downloadBlob(html, filename+'.html', 'text/html');
            break;
        case 'txt':
            const text = currentDoc.pages.map(p => p.content.replace(/<[^>]*>/g, '')).join('\n\n---\n\n');
            downloadBlob(text, filename+'.txt', 'text/plain');
            break;
        case 'jpg':
        case 'png':
            await downloadImage(format, filename);
            break;
        case 'pdf':
            await downloadPDF(fullContent, filename);
            break;
        case 'docx':
            downloadDOCX(fullContent, filename);
            break;
        case 'xlsx':
            downloadXLSX(filename);
            break;
        case 'json':
            downloadBlob(JSON.stringify(currentDoc, null, 2), filename+'.json', 'application/json');
            break;
    }
    closeModal('downloadModal');
    showNotification(`✅ Staženo jako ${format.toUpperCase()}`);
}

function downloadBlob(content, filename, type) {
    const blob = new Blob([content], {type});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = filename;
    a.click();
    URL.revokeObjectURL(url);
}

function downloadFileWithNativeDialog(filename, format) {
    const fullContent = currentDoc.pages.map((p, i) => `
        <div style="${i>0?'margin-top:40px;':''}">
            ${p.content}
        </div>
    `).join('');
    
    let content = '';
    let type = '';
    let ext = format;
    
    switch(format) {
        case 'html':
            content = `<!DOCTYPE html><html><head><meta charset="UTF-8"><title>${currentDoc.name}</title></head><body>${fullContent}</body></html>`;
            type = 'text/html';
            break;
        case 'txt':
            content = currentDoc.pages.map(p => p.content.replace(/<[^>]*>/g, '')).join('\n\n');
            type = 'text/plain';
            break;
        case 'pdf':
            downloadPDF(fullContent, filename);
            return;
        default:
            content = fullContent;
            type = 'text/html';
    }
    
    const blob = new Blob([content], {type});
    const url = URL.createObjectURL(blob);
    
    const a = document.createElement('a');
    a.href = url;
    a.download = filename + '.' + ext;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
}

async function downloadImage(format, filename) {
    const firstPage = document.querySelector('.page');
    if (!firstPage) return;
    
    const canvas = await html2canvas(firstPage, {scale: 2});
    const dataURL = canvas.toDataURL(`image/${format}`, 0.9);
    const a = document.createElement('a');
    a.href = dataURL;
    a.download = filename + '.' + format;
    a.click();
}

async function downloadPDF(fullContent, filename) {
    const { jsPDF } = window.jspdf;
    const pdf = new jsPDF(currentDoc.orientation, 'mm', currentDoc.pageSize);
    
    const pages = document.querySelectorAll('.page');
    
    for (let i = 0; i < pages.length; i++) {
        if (i > 0) pdf.addPage();
        
        const canvas = await html2canvas(pages[i], {scale: 1.5, useCORS: true});
        const imgData = canvas.toDataURL('image/png');
        
        const pageWidth = currentDoc.orientation === 'landscape' ? 297 : 210;
        const pageHeight = currentDoc.orientation === 'landscape' ? 210 : 297;
        
        const imgWidth = pageWidth;
        const imgHeight = (canvas.height * imgWidth) / canvas.width;
        
        pdf.addImage(imgData, 'PNG', 0, 0, imgWidth, Math.min(imgHeight, pageHeight));
    }
    
    pdf.save(filename + '.pdf');
}

function downloadDOCX(content, filename) {
    const html = `<html xmlns:o='urn:schemas-microsoft-com:office:office' xmlns:w='urn:schemas-microsoft-com:office:word'>
    <head><meta charset='utf-8'><title>${filename}</title></head><body>${content}</body></html>`;
    downloadBlob('\ufeff'+html, filename+'.doc', 'application/msword');
}

function downloadXLSX(filename) {
    const tables = currentDoc.pages.map(p => {
        const div = document.createElement('div');
        div.innerHTML = p.content;
        return Array.from(div.querySelectorAll('table')).map(t => t.outerHTML).join('\n');
    }).filter(t => t).join('\n');
    const xml = `<?xml version="1.0"?>
<?mso-application progid="Excel.Sheet"?>
<Workbook xmlns="urn:schemas-microsoft-com:office:spreadsheet">
<Worksheet ss:Name="Sheet1"><Table>${tables}</Table></Worksheet></Workbook>`;
    downloadBlob(xml, filename+'.xls', 'application/vnd.ms-excel');
}

function openWebMode() {
    const firstEditor = document.querySelector('.editor');
    webHTML = firstEditor ? firstEditor.innerHTML : '';
    document.getElementById('webEditor').value = webHTML;
    document.getElementById('webMode').classList.add('active');
    previewWeb();
}

function closeWebMode() {
    document.getElementById('webMode').classList.remove('active');
}

function previewWeb() {
    const html = document.getElementById('webEditor').value;
    document.getElementById('webPreview').innerHTML = html;
}

document.getElementById('webEditor')?.addEventListener('input', function() {
    if (document.getElementById('webMode').classList.contains('active')) {
        previewWeb();
    }
});

function applyWebToDoc() {
    const html = document.getElementById('webEditor').value;
    const firstEditor = document.querySelector('.editor');
    if (firstEditor) {
        firstEditor.innerHTML = html;
        currentDoc.pages[0].content = html;
        saveDoc();
    }
    closeWebMode();
    showNotification('✅ HTML kód aplikován do dokumentu');
}

function closeModal(id) {
    document.getElementById(id).classList.remove('active');
}

function showNotification(msg) {
    const n = document.getElementById('notif');
    n.textContent = msg;
    n.classList.add('show');
    setTimeout(() => n.classList.remove('show'), 3000);
}

window.onclick = function(e) {
    if (e.target.classList.contains('modal')) e.target.classList.remove('active');
};

window.onload = init;
</script>

</body>
</html>
