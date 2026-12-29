# Marketplace-ке жариялау

1. Visual Studio Marketplace Publisher Management бетінде `qazaqscript` publisher идентификаторын тіркеңіз немесе бар-жоғын тексеріңіз. `package.json` ішіндегі `publisher` мәні дәл осы идентификатормен сәйкес болуы керек.
2. Түбір бумада VSIX бумасын жасаңыз:

   ```powershell
   vsce package
   ```

3. Marketplace-ке жүктемей тексеру үшін VS Code-та `Extensions: Install from VSIX...` таңдаңыз немесе:

   ```powershell
   code --install-extension .\qazaqscript-language-0.1.0.vsix
   ```

4. Publisher тіркелгісі мен жариялау құқығын баптаған соң, нұсқаны `package.json` ішінде көтеріңіз. Қолмен жариялау үшін Publisher Management бетіндегі `New extension` арқылы `.vsix` жүктеңіз. `vsce` арқылы жариялау үшін publisher-ге кіріп, келесі пәрменді орындаңыз:

   ```powershell
   vsce login qazaqscript
   vsce publish
   ```

   `vsce login` жариялау тіркелгісін сұрағанда құпия мәнді терминалға ғана енгізіңіз; оны репозиторийге қоспаңыз. Marketplace authentication ережелерін жариялар алдында ресми нұсқаулықтан тексеріңіз. Microsoft 2027 жылғы 27 қаңтарда Azure DevOps global PAT қолдауын тоқтататынын хабарлады; содан кейін federated identity арқылы автоматты жариялауды қолданыңыз.

Ресми нұсқаулық: https://code.visualstudio.com/api/working-with-extensions/publishing-extension
