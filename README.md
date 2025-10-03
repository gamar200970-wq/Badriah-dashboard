<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ملف إنجاز الطالبات - وضع الخصوصية</title>
  <style>
    body {
      margin: 0;
      font-family: "Arial", sans-serif;
      background-color: #fafafa;
      direction: rtl;
    }
    /* ==== Header styling and branding ==== */
    header {
      background-color: #003f5c; /* deep blue header for contrast */
      color: #ffffff;
      padding: 20px 16px;
      text-align: center;
      position: relative;
    }
    /* Highlighted title box */
    .pulse-box {
      display: inline-block;
      padding: 12px 32px;
      border: 2px solid #ffffff;
      border-radius: 12px;
      /* Use a 3D floral background for an eye-catching effect. The image is stored
         alongside this HTML file and loaded locally. */
      background-image: url('flowers3d.png');
      background-size: cover;
      background-position: center;
      /* White text with subtle shadow improves readability against a busy backdrop */
      color: #ffffff;
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.8);
      font-size: 24px;
      font-weight: bold;
      animation: pulse 2.5s infinite;
    }
    /* Pulsing glow around the title box */
    @keyframes pulse {
      0%   { box-shadow: 0 0 0 0 rgba(246, 174, 45, 0.6); }
      50%  { box-shadow: 0 0 20px 12px rgba(246, 174, 45, 0.8); }
      100% { box-shadow: 0 0 0 0 rgba(246, 174, 45, 0.6); }
    }
    .info-container {
      margin-top: 12px;
      font-size: 14px;
    }
    .info-container input[type="text"] {
      width: 200px;
      margin-left: 8px;
      margin-bottom: 4px;
      padding: 4px;
      border: 1px solid #ccc;
      border-radius: 4px;
    }
    .info-container label {
      margin-left: 8px;
    }
    .info-container button {
      margin-top: 8px;
      padding: 6px 12px;
      background-color: #f6ae2d;
      border: none;
      border-radius: 4px;
      color: #fff;
      cursor: pointer;
    }
    .container {
      display: flex;
      min-height: calc(100vh - 64px);
    }
    .sidebar {
      width: 220px;
      background-color: #ffffff;
      border-left: 1px solid #ddd;
      overflow-y: auto;
    }
    .sidebar h2 {
      font-size: 18px;
      margin: 16px;
    }
    .student-list {
      list-style: none;
      padding: 0;
      margin: 0;
    }
    .student-list li {
      padding: 12px 16px;
      border-top: 1px solid #eee;
      display: flex;
      align-items: center;
    }
    .student-list li.active, .student-list li:hover {
      background-color: #edf5fa;
    }
    .content {
      flex: 1;
      padding: 20px;
      overflow-y: auto;
    }
    .upload-item {
      margin-bottom: 12px;
      border: 1px solid #ddd;
      padding: 8px;
      background-color: #fff;
    }
    .file-info {
      display: flex;
      align-items: center;
      justify-content: flex-start;
      margin-bottom: 6px;
    }
    .file-info a {
      color: #20639b;
      text-decoration: none;
    }
    .file-comment {
      margin-top: 6px;
    }
    .file-comment textarea {
      width: 100%;
      height: 60px;
      padding: 4px;
      border: 1px solid #ccc;
      border-radius: 4px;
      resize: vertical;
    }
    .file-comment .emoji-picker span {
      font-size: 20px;
      margin-right: 4px;
      cursor: pointer;
    }
    .file-comment button {
      padding: 4px 8px;
      background-color: #2ca02c;
      border: none;
      border-radius: 4px;
      color: white;
      margin-top: 4px;
      cursor: pointer;
    }
    .file-comment ul {
      list-style: none;
      padding: 0;
      margin-top: 6px;
    }
    .file-comment ul li {
      background-color: #f7f7f7;
      border: 1px solid #ddd;
      padding: 6px;
      margin-bottom: 4px;
    }
    .comment-meta {
      font-size: 12px;
      color: #666;
      margin-bottom: 4px;
    }
    /* Overlay for viewing files */
    #fileViewerOverlay {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0, 0, 0, 0.7);
      z-index: 2000;
      align-items: center;
      justify-content: center;
    }
    #fileViewerOverlay .viewer-content {
      width: 80%;
      height: 80%;
      background-color: #ffffff;
      border-radius: 8px;
      padding: 8px;
      display: flex;
      flex-direction: column;
      position: relative;
    }
    #fileViewerOverlay .viewer-content iframe {
      flex: 1;
      width: 100%;
      border: none;
    }
    #fileViewerOverlay .close-viewer {
      position: absolute;
      top: 8px;
      right: 8px;
      background: none;
      border: none;
      font-size: 24px;
      cursor: pointer;
    }
    /* Overlay for role selection */
    #roleSelectionOverlay {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0, 0, 0, 0.6);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 1000;
    }
    #roleSelectionOverlay .overlay-content {
      background-color: #fff;
      padding: 20px;
      border-radius: 8px;
      width: 300px;
      text-align: center;
    }
    #roleSelectionOverlay button {
      width: 100%;
      padding: 8px;
      margin-top: 10px;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }
    #roleSelectionOverlay select {
      width: 100%;
      padding: 6px;
      margin-top: 8px;
    }
    /* Hide elements for students */
    .teacher-only {
      display: none;
    }

    /* Signature of the designer */
    .designer-info {
      margin-top: 8px;
      font-size: 14px;
      color: #f6ae2d; /* match the warm yellow accent */
      text-align: center;
      font-weight: bold;
    }

    /* استجابة لأحجام الشاشات الصغيرة (الجوال) */
    @media (max-width: 600px) {
      .container {
        flex-direction: column;
      }
      .sidebar {
        width: 100%;
        border-left: none;
        border-bottom: 1px solid #ddd;
      }
      .content {
        padding: 12px;
      }
      #roleSelectionOverlay .overlay-content {
        width: 80%;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="pulse-box">ملف إنجاز الطالبات</div>
    <!-- Signature line to credit the designer -->
    <div class="designer-info">تصميم أ/ بدرية الزهراني</div>
    <div class="info-container" id="infoContainer">
      <label>اسم المعلمة: <input type="text" id="teacherName" placeholder="اسم المعلمة"></label>
      <label>اسم المدرسة: <input type="text" id="schoolName" placeholder="اسم المدرسة"></label>
      <label>العام الدراسي: <input type="text" id="schoolYear" placeholder="مثال: 1446/1447"></label>
      <button id="saveInfoBtn">حفظ المعلومات</button>
      <div id="infoDisplay" style="margin-top:8px; font-weight: bold;"></div>
      <!-- زر تبديل الدور للعودة إلى اختيار المعلمة/الطالبة (يظهر للمعلمة فقط) -->
      <button id="switchRoleBtn" style="margin-top: 8px; margin-left: 8px; padding: 6px 12px; background-color: #f6ae2d; color: #003f5c; border: none; border-radius: 4px; cursor: pointer;">العودة لاختيار الدور</button>

      <!-- أزرار تصدير واستيراد البيانات (ستظهر للمعلمة فقط عبر جافاسكريبت) -->
      <button id="exportDataBtn" style="margin-top: 8px; margin-left: 8px; padding: 6px 12px; background-color: #f6ae2d; color: #003f5c; border: none; border-radius: 4px; cursor: pointer; display: none;">حفظ البيانات</button>
      <button id="importDataBtn" style="margin-top: 8px; margin-left: 8px; padding: 6px 12px; background-color: #2ca02c; color: #ffffff; border: none; border-radius: 4px; cursor: pointer; display: none;">استيراد البيانات</button>
    </div>
  </header>
  <div id="roleSelectionOverlay">
    <div class="overlay-content">
      <h3>من أنت؟</h3>
      <button id="chooseTeacherBtn" style="background-color:#003f5c; color:white;">معلمة</button>
      <button id="chooseStudentBtn" style="background-color:#f6ae2d; color:white;">طالبة</button>
      <div id="studentSelectContainer" style="display:none; margin-top:10px;">
        <select id="studentSelect">
        </select>
        <button id="confirmStudentBtn" style="background-color:#2ca02c; color:white; margin-top:8px;">تأكيد</button>
      </div>
    </div>
  </div>
  <div class="container">
    <aside class="sidebar teacher-only" id="sidebar">
      <h2>الطالبات</h2>
      <ul class="student-list" id="studentList"></ul>
      <div style="padding: 12px; border-top: 1px solid #eee;">
        <label for="newStudentName" style="font-size: 14px; display: block; margin-bottom: 4px;">إضافة طالبة جديدة</label>
        <input type="text" id="newStudentName" placeholder="اسم الطالبة" style="width: 100%; padding: 6px; border: 1px solid #ccc; margin-bottom: 8px;">
        <button id="addStudentBtn" style="width: 100%; padding: 8px; background-color: #20639b; color: white; border: none; border-radius: 4px; cursor: pointer;">أضف</button>
      </div>
    </aside>
    <main class="content" id="contentArea"></main>

  <!-- ملف لعرض الملفات داخل الصفحة -->
  <div id="fileViewerOverlay">
    <div class="viewer-content">
      <button class="close-viewer" id="closeFileViewer">×</button>
      <iframe id="fileViewerFrame"></iframe>
    </div>
  </div>
  </div>
  <script>
    // Role and current student
    let currentRole = null;
    let currentStudentId = null;
    // Students array and data per student
    let students = [];
    let studentData = {};
    /**
     * Load data from storage or initialize defaults.
     */
    function loadDataFromStorage() {
      try {
        const storedStudents = localStorage.getItem('students');
        const storedData = localStorage.getItem('studentData');
        if (storedStudents && storedData) {
          students = JSON.parse(storedStudents);
          studentData = JSON.parse(storedData);
          // Ensure comments arrays and restore URL from stored data
          Object.values(studentData).forEach(entry => {
            entry.uploads.forEach(u => {
              // تعيين التعليقات إذا كانت غير موجودة
              if (!u.comments) u.comments = [];
              // في حالة وجود بيانات Data URL مخزنة، نعيّن خاصية url بها
              if (u.data && !u.url) {
                u.url = u.data;
              }
            });
          });
        } else {
          students = [
            { id: 'student1', name: 'الطالبة ١' },
            { id: 'student2', name: 'الطالبة ٢' }
          ];
          studentData = {};
          students.forEach(s => {
            studentData[s.id] = { uploads: [] };
          });
        }
      } catch (e) {
        console.warn('تعذر تحميل البيانات من التخزين المحلي', e);
      }
    }
    /**
     * Save data to storage (students and studentData). Remove transient properties like url.
     */
    function saveDataToStorage() {
      try {
        localStorage.setItem('students', JSON.stringify(students));
        const dataToSave = {};
        Object.keys(studentData).forEach(id => {
          const entry = studentData[id];
          dataToSave[id] = {
            // حفظ اسم الملف، التاريخ، التعليقات، وعنوان البيانات لضمان إمكانية المعاينة لاحقًا
            uploads: entry.uploads.map(u => ({ name: u.name, date: u.date, comments: u.comments, data: u.data || u.url }))
          };
        });
        localStorage.setItem('studentData', JSON.stringify(dataToSave));
      } catch (e) {
        console.warn('تعذر حفظ البيانات', e);
      }
    }
    /**
     * Load general info from localStorage.
     */
    function loadGeneralInfo() {
      try {
        const info = JSON.parse(localStorage.getItem('generalInfo'));
        if (info) {
          if (info.teacher) document.getElementById('teacherName').value = info.teacher;
          if (info.school) document.getElementById('schoolName').value = info.school;
          if (info.year) document.getElementById('schoolYear').value = info.year;
          updateInfoDisplay(info);
        }
      } catch (e) {}
    }
    /**
     * Save general info to localStorage and update display.
     */
    function saveGeneralInfo() {
      const teacher = document.getElementById('teacherName').value.trim();
      const school = document.getElementById('schoolName').value.trim();
      const year = document.getElementById('schoolYear').value.trim();
      const info = { teacher, school, year };
      try { localStorage.setItem('generalInfo', JSON.stringify(info)); } catch (e) {}
      updateInfoDisplay(info);
    }
    /**
     * Update info display.
     */
    function updateInfoDisplay(info) {
      const display = document.getElementById('infoDisplay');
      const parts = [];
      if (info.teacher) parts.push(`المعلمة: ${info.teacher}`);
      if (info.school) parts.push(`المدرسة: ${info.school}`);
      if (info.year) parts.push(`العام الدراسي: ${info.year}`);
      display.textContent = parts.join(' – ');
    }
    /**
     * Initialize student list in sidebar.
     */
    function initStudentList() {
      const listEl = document.getElementById('studentList');
      listEl.innerHTML = '';
      students.forEach((student, index) => {
        const li = document.createElement('li');
        li.dataset.studentId = student.id;
        if (index === 0) li.classList.add('active');
        const nameSpan = document.createElement('span');
        nameSpan.textContent = student.name;
        nameSpan.style.flex = '1';
        li.appendChild(nameSpan);
        // Edit and delete icons (teacher only) added later in renderUIForRole
        listEl.appendChild(li);
      });
    }
    /**
     * Initialize pages for each student.
     */
    function initStudentPages() {
      const contentArea = document.getElementById('contentArea');
      contentArea.innerHTML = '';
      // إنشاء الصفحة الرئيسية للمعلمة
      const home = document.createElement('section');
      home.id = 'home-page';
      home.classList.add('home-page');
      const homeTitle = document.createElement('h2');
      homeTitle.textContent = 'الصفحة الرئيسية';
      const homeDesc = document.createElement('p');
      homeDesc.textContent = 'اختَر اسم الطالبة من القائمة على اليمين لعرض صفحتها.';
      home.appendChild(homeTitle);
      home.appendChild(homeDesc);
      contentArea.appendChild(home);
      // إنشاء صفحات الطالبات
      students.forEach((student) => {
        const page = document.createElement('section');
        page.id = student.id;
        page.classList.add('student-page');
        // لا نضيف الفئة active هنا؛ سيتم التحكم في الظهور عبر الدوال
        const title = document.createElement('h2');
        title.textContent = `صفحة ${student.name}`;
        page.appendChild(title);
        // زر العودة للصفحة الرئيسية (معلمة فقط)
        const backBtn = document.createElement('button');
        backBtn.textContent = 'العودة للرئيسية';
        backBtn.classList.add('back-home-btn', 'teacher-only');
        backBtn.style.margin = '8px 0';
        backBtn.style.padding = '6px 12px';
        backBtn.style.backgroundColor = '#f6ae2d';
        backBtn.style.color = 'white';
        backBtn.style.border = 'none';
        backBtn.style.borderRadius = '4px';
        backBtn.style.cursor = 'pointer';
        backBtn.addEventListener('click', () => {
          goHome();
        });
        page.appendChild(backBtn);
        // زر حذف الطالبة داخل صفحة الطالبة (يظهر للمعلمة فقط)
        const deleteStudentBtn = document.createElement('button');
        deleteStudentBtn.textContent = 'حذف الطالبة';
        deleteStudentBtn.classList.add('delete-student-btn', 'teacher-only');
        // تنسيق الزر
        deleteStudentBtn.style.margin = '8px 0';
        deleteStudentBtn.style.padding = '6px 12px';
        deleteStudentBtn.style.backgroundColor = '#d9534f';
        deleteStudentBtn.style.color = 'white';
        deleteStudentBtn.style.border = 'none';
        deleteStudentBtn.style.borderRadius = '4px';
        deleteStudentBtn.style.cursor = 'pointer';
        // عند النقر يظهر تأكيد الحذف ثم يتم استدعاء دالة حذف الطالبة
        deleteStudentBtn.addEventListener('click', () => {
          const confirmDelete = confirm(`هل أنت متأكد من حذف الطالبة ${student.name}؟`);
          if (confirmDelete) {
            deleteStudent(student.id);
          }
        });
        page.appendChild(deleteStudentBtn);
        // Upload section
        const uploadSection = document.createElement('div');
        uploadSection.classList.add('upload-section');
        const uploadLabel = document.createElement('label');
        uploadLabel.textContent = 'تحميل الملف (للطالبة)';
        uploadLabel.setAttribute('for', `fileInput-${student.id}`);
        uploadSection.appendChild(uploadLabel);
        // اختيار نوع الملف المراد رفعه (ملفات عامة، صور من الألبوم، تصوير بالكاميرا)
        const fileTypeSelect = document.createElement('select');
        fileTypeSelect.style.marginRight = '8px';
        const optAny = document.createElement('option');
        optAny.value = 'any';
        optAny.textContent = 'اختيار من الملفات';
        const optImage = document.createElement('option');
        optImage.value = 'image';
        optImage.textContent = 'اختيار من الألبوم';
        const optCamera = document.createElement('option');
        optCamera.value = 'camera';
        optCamera.textContent = 'التصوير بالكاميرا';
        fileTypeSelect.appendChild(optAny);
        fileTypeSelect.appendChild(optImage);
        fileTypeSelect.appendChild(optCamera);
        uploadSection.appendChild(fileTypeSelect);
        // عنصر رفع الملفات
        const fileInput = document.createElement('input');
        fileInput.type = 'file';
        fileInput.multiple = true;
        fileInput.id = `fileInput-${student.id}`;
        fileInput.addEventListener('change', (e) => handleFileUpload(student.id, e));
        uploadSection.appendChild(fileInput);
        // تحديث نوع الإدخال بناءً على اختيار المستخدم
        fileTypeSelect.addEventListener('change', function() {
          if (this.value === 'any') {
            fileInput.accept = '';
            fileInput.removeAttribute('capture');
          } else if (this.value === 'image') {
            fileInput.accept = 'image/*';
            fileInput.removeAttribute('capture');
          } else if (this.value === 'camera') {
            fileInput.accept = 'image/*';
            fileInput.setAttribute('capture', 'environment');
          }
        });
        const uploadsList = document.createElement('ul');
        uploadsList.id = `uploads-${student.id}`;
        uploadSection.appendChild(uploadsList);
        page.appendChild(uploadSection);
        contentArea.appendChild(page);
      });
    }
    /**
     * Render uploads for a student page based on current role.
     */
    function renderUploads(studentId) {
      const uploadsList = document.getElementById(`uploads-${studentId}`);
      uploadsList.innerHTML = '';
      const uploads = studentData[studentId].uploads;
      uploads.forEach((item, index) => {
        const li = document.createElement('li');
        li.classList.add('upload-item');
        const date = new Date(item.date);
        const dateStr = date.toLocaleDateString('ar-SA', { day: '2-digit', month: '2-digit', year: 'numeric' });
        const infoDiv = document.createElement('div');
        infoDiv.classList.add('file-info');
        const link = document.createElement('a');
        link.textContent = item.name;
        if (item.url) { link.href = item.url; link.target = '_blank'; }
        else { link.href = '#'; link.style.pointerEvents = 'none'; }
        infoDiv.appendChild(link);
        const dateSpan = document.createElement('span');
        dateSpan.textContent = ' - ' + dateStr;
        dateSpan.style.marginRight = '8px';
        infoDiv.appendChild(dateSpan);
        // Icon to view the file in a new tab
        const viewIcon = document.createElement('span');
        viewIcon.textContent = '🔗';
        viewIcon.title = 'فتح الملف';
        viewIcon.style.cursor = 'pointer';
        viewIcon.style.marginRight = '8px';
        viewIcon.addEventListener('click', (e) => {
          e.stopPropagation();
          if (item.url) {
            openFileViewer(item.url);
          }
        });
        infoDiv.appendChild(viewIcon);
        // Delete icon
        const delIcon = document.createElement('span');
        delIcon.textContent = '🗑️';
        delIcon.title = 'حذف الملف';
        delIcon.style.cursor = 'pointer';
        delIcon.dataset.index = index;
        delIcon.addEventListener('click', (e) => {
          e.stopPropagation();
          deleteFile(studentId, parseInt(delIcon.dataset.index));
        });
        infoDiv.appendChild(delIcon);
        li.appendChild(infoDiv);
        // Comment block
        const commentDiv = document.createElement('div');
        commentDiv.classList.add('file-comment');
        // Textarea for teacher comment
        const commentInput = document.createElement('textarea');
        commentInput.placeholder = 'تعليق المعلمة...';
        // Emoji picker
        const emojiPicker = document.createElement('div');
        emojiPicker.classList.add('emoji-picker');
        const emojis = ['👍','😊','🎉','🌟','👏'];
        emojis.forEach(emoji => {
          const span = document.createElement('span');
          span.textContent = emoji;
          span.addEventListener('click', () => {
            commentInput.value += emoji;
            commentInput.focus();
          });
          emojiPicker.appendChild(span);
        });
        // Submit button
        const submitBtn = document.createElement('button');
        submitBtn.textContent = 'إرسال التعليق';
        submitBtn.addEventListener('click', () => {
          submitFileComment(studentId, index, commentInput);
        });
        // Comments list
        const cList = document.createElement('ul');
        item.comments = item.comments || [];
        item.comments.forEach(comment => {
          const cLi = document.createElement('li');
          const cDate = new Date(comment.date);
          const cDateStr = cDate.toLocaleDateString('ar-SA', { day:'2-digit', month:'2-digit', year:'numeric' });
          const meta = document.createElement('div');
          meta.classList.add('comment-meta');
          meta.textContent = `${comment.teacher} - ${cDateStr}`;
          const p = document.createElement('p');
          p.textContent = comment.text;
          cLi.appendChild(meta);
          cLi.appendChild(p);
          cList.appendChild(cLi);
        });
        // Append depending on role
        // If teacher, show comment input and emoji and submit; if student, hide
        if (currentRole === 'teacher') {
          commentDiv.appendChild(commentInput);
          commentDiv.appendChild(emojiPicker);
          commentDiv.appendChild(submitBtn);
        }
        // In both roles show comments list
        commentDiv.appendChild(cList);
        li.appendChild(commentDiv);
        // إظهار رمز حذف الملف للجميع؛ تظهر رسالة تأكيد عند الحذف
        uploadsList.appendChild(li);
      });
    }
    /**
     * Handle file upload
     */
    function handleFileUpload(studentId, event) {
      const files = Array.from(event.target.files);
      if (!files.length) return;
      // قراءة الملفات كعناوين بيانات (Data URL) للحفاظ على إمكانية المعاينة بعد إعادة التحميل
      files.forEach(file => {
        const reader = new FileReader();
        reader.onload = function(e) {
          const dataUrl = e.target.result;
          // حفظ الملف مع التاريخ وعنوان البيانات في كل من url و data
          studentData[studentId].uploads.push({ name: file.name, date: new Date(), url: dataUrl, data: dataUrl, comments: [] });
          // إعادة عرض الملفات وتخزين البيانات بعد اكتمال قراءة كل ملف
          renderUploads(studentId);
          saveDataToStorage();
        };
        reader.readAsDataURL(file);
      });
      // إعادة تعيين قيمة الإدخال لإتاحة رفع الملفات مرة أخرى
      event.target.value = '';
    }
    /**
     * Delete file
     */
    function deleteFile(studentId, index) {
      const uploads = studentData[studentId].uploads;
      if (!uploads || index < 0 || index >= uploads.length) return;
      const fileItem = uploads[index];
      const ok = confirm(`هل أنت متأكد من حذف الملف ${fileItem.name}؟`);
      if (!ok) return;
      if (fileItem.url && fileItem.url.startsWith('blob:')) {
        try {
          URL.revokeObjectURL(fileItem.url);
        } catch (e) {}
      }
      uploads.splice(index,1);
      renderUploads(studentId);
      saveDataToStorage();
    }
    /**
     * Submit comment for a file
     */
    function submitFileComment(studentId, fileIndex, inputEl) {
      const text = inputEl.value.trim();
      if (!text) return;
      const comment = { text: text, date: new Date(), teacher: 'المعلمة' };
      const uploads = studentData[studentId].uploads;
      uploads[fileIndex].comments.push(comment);
      inputEl.value = '';
      renderUploads(studentId);
      saveDataToStorage();
    }
    /**
     * Add new student
     */
    function addNewStudent(name) {
      const id = 'student-' + Date.now() + '-' + Math.floor(Math.random() * 1000);
      students.push({ id: id, name: name });
      studentData[id] = { uploads: [] };
      saveDataToStorage();
      initStudentList();
      initStudentPages();
      renderUIForRole();
    }
    /**
     * Render UI based on role: teacher or student
     */
    function renderUIForRole() {
      const sidebar = document.getElementById('sidebar');
      const addSection = document.getElementById('newStudentName');
      if (currentRole === 'teacher') {
        // Show sidebar and teacher-only features
        sidebar.classList.remove('teacher-only');
        // Setup list items with edit and delete icons
        const listEl = document.getElementById('studentList');
        listEl.querySelectorAll('li').forEach(li => {
          // If icons already exist, skip
          if (li.querySelector('.edit-icon')) return;
          const studentId = li.dataset.studentId;
          // Edit icon
          const editIcon = document.createElement('span');
          editIcon.textContent = '✏️';
          editIcon.classList.add('edit-icon');
          editIcon.title = 'تعديل الاسم';
          editIcon.style.marginLeft = '8px';
          editIcon.style.cursor = 'pointer';
          editIcon.addEventListener('click', (e) => {
            e.stopPropagation();
            editStudent(studentId);
          });
          // Delete icon for student
          const delStudentIcon = document.createElement('span');
          delStudentIcon.textContent = '🗑️';
          delStudentIcon.classList.add('delete-icon');
          delStudentIcon.title = 'حذف الطالبة';
          delStudentIcon.style.marginLeft = '8px';
          delStudentIcon.style.cursor = 'pointer';
          delStudentIcon.addEventListener('click', (e) => {
            e.stopPropagation();
            deleteStudent(studentId);
          });
          li.appendChild(editIcon);
          li.appendChild(delStudentIcon);
          li.addEventListener('click', () => {
            openStudentPage(studentId);
          });
        });
      } else if (currentRole === 'student') {
        // Hide sidebar
        sidebar.classList.add('teacher-only');
      }
      // إظهار أو إخفاء الصفحة الرئيسية حسب الدور
      const homePage = document.getElementById('home-page');
      if (homePage) {
        if (currentRole === 'teacher') {
          // إذا كانت المعلمة ولم يتم اختيار طالبة، أظهر الصفحة الرئيسية
          if (!currentStudentId) {
            homePage.style.display = 'block';
          }
        } else {
          // الطالبات لا يمكنهن رؤية الصفحة الرئيسية
          homePage.style.display = 'none';
        }
      }
      // Render all pages with current role context
      students.forEach(student => {
        renderUploads(student.id);
      });
      // إظهار الصفحات بناءً على الدور والحالة الحالية
      if (currentRole === 'student') {
        // إذا كان المستخدم طالبة، لا يظهر إلا صفحتها
        document.querySelectorAll('.student-page').forEach(page => {
          page.style.display = (page.id === currentStudentId) ? 'block' : 'none';
        });
      } else if (currentRole === 'teacher') {
        // إذا كانت معلمة
        if (currentStudentId) {
          // إذا تم اختيار طالبة، أظهر صفحتها فقط
          document.querySelectorAll('.student-page').forEach(page => {
            page.style.display = (page.id === currentStudentId) ? 'block' : 'none';
          });
        } else {
          // إذا لم يتم اختيار طالبة (في الصفحة الرئيسية)، أخفِ جميع الصفحات
          document.querySelectorAll('.student-page').forEach(page => {
            page.style.display = 'none';
          });
        }
      }

      // إظهار أو إخفاء أزرار حذف الطالبة داخل الصفحات بناءً على الدور
      document.querySelectorAll('.delete-student-btn').forEach(btn => {
        if (currentRole === 'teacher') {
          btn.classList.remove('teacher-only');
        } else {
          btn.classList.add('teacher-only');
        }
      });

      // إظهار أو إخفاء زر العودة للرئيسية داخل صفحات الطالبات
      document.querySelectorAll('.back-home-btn').forEach(btn => {
        if (currentRole === 'teacher') {
          btn.classList.remove('teacher-only');
        } else {
          btn.classList.add('teacher-only');
        }
      });

      // إظهار زر تبديل الدور دائمًا لكل من المعلمة والطالبة
      const switchRoleBtn = document.getElementById('switchRoleBtn');
      if (switchRoleBtn) {
        switchRoleBtn.style.display = 'inline-block';
      }

      // إظهار أو إخفاء أزرار التصدير والاستيراد حسب الدور
      const exportBtn = document.getElementById('exportDataBtn');
      const importBtn = document.getElementById('importDataBtn');
      if (exportBtn) {
        exportBtn.style.display = (currentRole === 'teacher') ? 'inline-block' : 'none';
      }
      if (importBtn) {
        importBtn.style.display = (currentRole === 'teacher') ? 'inline-block' : 'none';
      }
    }

    /**
     * فتح عارض الملفات لعرض محتوى الملف داخل الصفحة
     */
    function openFileViewer(url) {
      const overlay = document.getElementById('fileViewerOverlay');
      const frame = document.getElementById('fileViewerFrame');
      frame.src = url;
      overlay.style.display = 'flex';
    }
    /**
     * إغلاق عارض الملفات
     */
    function closeFileViewer() {
      const overlay = document.getElementById('fileViewerOverlay');
      const frame = document.getElementById('fileViewerFrame');
      overlay.style.display = 'none';
      frame.src = '';
    }
    /**
     * Edit student name
     */
    function editStudent(studentId) {
      const student = students.find(s => s.id === studentId);
      if (!student) return;
      const newName = prompt('اكتب الاسم الجديد للطالبة:', student.name);
      if (newName && newName.trim()) {
        student.name = newName.trim();
        saveDataToStorage();
        initStudentList();
        initStudentPages();
        renderUIForRole();
      }
    }
    /**
     * Delete a student completely
     */
    function deleteStudent(studentId) {
      const student = students.find(s => s.id === studentId);
      if (!student) return;
      const confirmDelete = confirm(`هل أنت متأكد من حذف الطالبة ${student.name}?`);
      if (!confirmDelete) return;
      students = students.filter(s => s.id !== studentId);
      delete studentData[studentId];
      saveDataToStorage();
      initStudentList();
      initStudentPages();
      // If teacher, re-render; if student and this is their page, return to overlay or nothing
      if (currentRole === 'teacher') {
        renderUIForRole();
      } else if (currentRole === 'student' && currentStudentId === studentId) {
        // Reset role and show overlay again
        currentRole = null;
        currentStudentId = null;
        document.getElementById('roleSelectionOverlay').style.display = 'flex';
      }
    }
    /**
     * Switch to a student page
     */
    function openStudentPage(studentId) {
      // إخفاء الصفحة الرئيسية
      const home = document.getElementById('home-page');
      if (home) home.style.display = 'none';
      // إظهار الصفحة المختارة وإخفاء الأخرى
      document.querySelectorAll('.student-page').forEach(page => {
        page.style.display = (page.id === studentId) ? 'block' : 'none';
      });
      // تحديث تمييز القائمة الجانبية
      document.querySelectorAll('.student-list li').forEach(li => {
        li.classList.toggle('active', li.dataset.studentId === studentId);
      });
      // تحديث معرف الطالب الحالي
      currentStudentId = studentId;
    }

    /**
     * الانتقال إلى الصفحة الرئيسية للمعلمة
     */
    function goHome() {
      currentStudentId = null;
      // إخفاء جميع صفحات الطالبات
      document.querySelectorAll('.student-page').forEach(page => {
        page.style.display = 'none';
      });
      // إزالة تمييز العناصر في القائمة الجانبية
      document.querySelectorAll('.student-list li').forEach(li => li.classList.remove('active'));
      // إظهار الصفحة الرئيسية
      const home = document.getElementById('home-page');
      if (home) home.style.display = 'block';
    }

    /**
     * تصدير بيانات الملف إلى ملف JSON. يتضمن الطلاب وأعمالهم والمعلومات العامة.
     */
    function exportData() {
      const data = {
        students: students,
        studentData: studentData,
        info: {
          teacherName: document.getElementById('teacherName').value || '',
          schoolName: document.getElementById('schoolName').value || '',
          schoolYear: document.getElementById('schoolYear').value || ''
        }
      };
      const jsonStr = JSON.stringify(data);
      const blob = new Blob([jsonStr], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'portfolio_data.json';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }

    /**
     * استيراد بيانات الملف من ملف JSON مخزن مسبقاً. يستبدل بيانات الطلاب والمعلومات العامة.
     */
    function importData() {
      const fileInput = document.createElement('input');
      fileInput.type = 'file';
      fileInput.accept = 'application/json';
      fileInput.style.display = 'none';
      fileInput.addEventListener('change', (event) => {
        const file = event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const imported = JSON.parse(e.target.result);
            if (imported.students && imported.studentData) {
              students = imported.students;
              studentData = imported.studentData;
              // استعادة المعلومات العامة إن وجدت
              if (imported.info) {
                document.getElementById('teacherName').value = imported.info.teacherName || '';
                document.getElementById('schoolName').value = imported.info.schoolName || '';
                document.getElementById('schoolYear').value = imported.info.schoolYear || '';
                saveGeneralInfo();
              }
              // حفظ واستعادة البيانات
              saveDataToStorage();
              // إعادة إنشاء قائمة الطالبات والصفحات
              initStudentList();
              initStudentPages();
              renderUIForRole();
              alert('تم استيراد البيانات بنجاح.');
            } else {
              alert('ملف بيانات غير صالح.');
            }
          } catch (err) {
            alert('تعذر قراءة الملف.');
          }
        };
        reader.readAsText(file);
      });
      // Trigger file selection
      document.body.appendChild(fileInput);
      fileInput.click();
      document.body.removeChild(fileInput);
    }
    /**
     * Show role selection overlay and handle choices
     */
    function showRoleSelection() {
      const overlay = document.getElementById('roleSelectionOverlay');
      overlay.style.display = 'flex';
      const teacherBtn = document.getElementById('chooseTeacherBtn');
      const studentBtn = document.getElementById('chooseStudentBtn');
      const studentSelectContainer = document.getElementById('studentSelectContainer');
      const studentSelect = document.getElementById('studentSelect');
      const confirmStudentBtn = document.getElementById('confirmStudentBtn');
      teacherBtn.addEventListener('click', () => {
        currentRole = 'teacher';
        overlay.style.display = 'none';
        renderUIForRole();
        // عندما تختار المعلمة، انتقل للصفحة الرئيسية لسهولة التصفح
        goHome();
      });
      studentBtn.addEventListener('click', () => {
        // Populate student select
        studentSelect.innerHTML = '';
        students.forEach(s => {
          const opt = document.createElement('option');
          opt.value = s.id;
          opt.textContent = s.name;
          studentSelect.appendChild(opt);
        });
        studentSelectContainer.style.display = 'block';
      });
      confirmStudentBtn.addEventListener('click', () => {
        const selId = studentSelect.value;
        if (selId) {
          currentRole = 'student';
          currentStudentId = selId;
          overlay.style.display = 'none';
          renderUIForRole();
        }
      });
    }
    // Event listeners
    document.addEventListener('DOMContentLoaded', () => {
      loadDataFromStorage();
      loadGeneralInfo();
      initStudentList();
      initStudentPages();
      // Save info button
      document.getElementById('saveInfoBtn').addEventListener('click', saveGeneralInfo);
      // Add student button
      document.getElementById('addStudentBtn').addEventListener('click', () => {
        const input = document.getElementById('newStudentName');
        const name = input.value.trim();
        if (!name) return;
        addNewStudent(name);
        input.value = '';
      });
      showRoleSelection();

      // ربط زر إغلاق عارض الملفات
      const closeBtn = document.getElementById('closeFileViewer');
      if (closeBtn) {
        closeBtn.addEventListener('click', closeFileViewer);
      }

      // ربط زر تبديل الدور (العودة لاختيار الدور)
      const switchRoleBtn = document.getElementById('switchRoleBtn');
      if (switchRoleBtn) {
        switchRoleBtn.addEventListener('click', () => {
          // إعادة تعيين الدور والطالب الحالي
          currentRole = null;
          currentStudentId = null;
          // إخفاء كل الصفحات وإظهار اختيار الدور
          document.querySelectorAll('.student-page').forEach(page => page.style.display = 'none');
          const home = document.getElementById('home-page');
          if (home) home.style.display = 'none';
          // إخفاء الشريط الجانبي أثناء اختيار الدور
          const sidebar = document.getElementById('sidebar');
          sidebar.classList.add('teacher-only');
          // عرض نافذة اختيار الدور
          document.getElementById('roleSelectionOverlay').style.display = 'flex';
        });
      }

      // ربط زر حفظ البيانات (تصدير) وزر الاستيراد
      const exportBtn = document.getElementById('exportDataBtn');
      if (exportBtn) {
        exportBtn.addEventListener('click', exportData);
      }
      const importBtn = document.getElementById('importDataBtn');
      if (importBtn) {
        importBtn.addEventListener('click', importData);
      }
    });
  </script>
</body>
</html>
