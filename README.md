function advancedProcess(text, keywordStr) {
    const slash = getSlashChar();
    const keywords = keywordStr.split(',').map(k => k.trim()).filter(k => k);
    if (keywords.length === 0) return baseProcess(text);

    const lines = text.split('\n');
    return lines.map(line => {
        let result = line.trim();
        if (!result) return '';

        // 基礎清理
        result = result.replace(/^["'“”‘’「」]|["'“”‘’「」]$/g, '')
                       .replace(/[\\＼]/g, '/')
                       .replace(/：/g, ':');
                
        // 截斷到第一個關鍵字位置
        const pattern = new RegExp(`.*?(?=(${keywords.map(k => k.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')).join('|')}))`, 'i');
        result = result.replace(pattern, '');
                
        // 統一替換為目標分隔符
        result = result.replace(/\//g, slash);
                
        // 清理版本號多餘字元 (保留 e/s + 數字)
        result = result.replace(/(e\d+).*?(?=\.)/i, '$1');
        result = result.replace(/(s\d+).*?(?=\.)/i, '$1');

        // *** 新增這一行：將 URL 編碼的中文字元解碼 ***
        result = decodeURIComponent(result);
                
        return result;
    }).join('\n');
}
