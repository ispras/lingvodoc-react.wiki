1. Преобразуйте ваши словари Starling в формат .csv

На данный момент конвертация в формат .csv стандартными шагами возможна с использованием версии приложения [2.7.0-b56624d](https://starlingdb.org/download/star4win-2.7.0-b56624d.exe) в операционной системе Windows 10 Pro.

![2024-04-19_15-00-28 (2)](https://github.com/ispras/lingvodoc-react/assets/18721530/71c67c56-85f2-4b3c-b67d-61ab2a54cdd1)

Последовательность шагов:
  - Откройте программу Star4win (Starling)
  - В верхнем меню нажмите Assist и выберите Procedures
  - В следующем окне выберите CONVERT
  - Далее выберите Converting DBF's to text files/delimeted (обычно второй пункт в выпадающем списке), нажмите OK

![2024-04-19_15-02-05](https://github.com/ispras/lingvodoc-react/assets/18721530/71457af6-b0a5-44ae-94c0-f32afa1452cb)

  - В диалоговом окне кликните кнопку сверху для выбора файла базы данных, либо введите имя файла вручную

![2024-04-19_15-05-26](https://github.com/ispras/lingvodoc-react/assets/18721530/403d3045-cc55-4642-ae67-521d30556aff)
<img width="1153" height="718" alt="323952056-403d3045-cc55-4642-ae67-521d30556aff" src="https://github.com/user-attachments/assets/8771a18f-2f75-451b-a556-367d5d9187b5" />

  - В поле Target file введите имя конечного файла, в поле Delimiter вбейте пять решёток `#####`, поле Parentheses оставить пустым и в поле Encoding выбрать UTF-8

2. Далее следуйте [видеоинструкции](https://youtu.be/tp3i1pfh6Cc)

ВНИМАНИЕ: в случае проблем, связанных с экспортером файлов в Starling, дополнительную информацию можно найти [здесь](https://github.com/ispras/lingvodoc-react/issues/1118).