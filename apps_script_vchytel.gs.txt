// ============================================================================
// GOOGLE APPS SCRIPT ДЛЯ ВЧИТЕЛЯ «ХРОНІКИ ЗОЛОТОГО СУВОЮ · ТОМ 4»
// Автоматично створює окрему вкладку для кожного класу (6-А, 7-Б, 8-А)
// і записує туди результати учнів із веб-тренажера.
// ============================================================================

function doPost(e) {
  try {
    var data = JSON.parse(e.postData.contents);
    var ss = SpreadsheetApp.getActiveSpreadsheet();
    var sheetName = String(data.className || "Загальний").substring(0, 30);
    var sheet = ss.getSheetByName(sheetName);
    if (!sheet) {
      sheet = ss.insertSheet(sheetName);
      sheet.appendRow(["Дата і час", "Клас", "Код учня (анонімно)", "Код варіанта (seed)", "Набрано балів", "Максимум"]);
      sheet.getRange(1, 1, 1, 6).setFontWeight("bold").setBackground("#E6F4EC");
    }
    sheet.appendRow([
      data.date || new Date().toLocaleString("uk-UA"),
      data.className || "",
      data.studentCode || data.code || "ANON",
      data.seed || "",
      data.score || 0,
      data.total || 5
    ]);
    return ContentService.createTextOutput(JSON.stringify({ status: "ok" }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ status: "error", message: String(err) }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
