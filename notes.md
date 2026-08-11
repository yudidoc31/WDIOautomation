Buat Folder Baru -> mkdir wdio
                 -> cd wdio
                 -> node -v  ~ v22.12.0
                 -> npm -v ~ 
                 -> npm list @wdio/cli ~

# ---KETERANGAN---
 x) karena @wdio/cli belum terpasang diproject (empty) solusi "Create folder baru/masuk ke foldernya.
                -> npm init -y ~ file json terbuat
                -> npm create wdio@latest . ~ Need to install the following packages:
                                              create-wdio@9.30.0
                                              Ok to proceed? (y): y enter
                                              Installing @wdio/cli to initialize project...
                                              ✔ Success!

                                               A project named "wdio" was detected at "C:\Users\Yudi Mulyadi\OneDrive\Documents\studywdio\wdio", correct? (Y/n): Y
                                               ✅ E2E Testing - of Web or Mobile Applications

                                               ? Where is your automation backend located?
                                                ❯ On my local machine

                                               ? Which environment you would like to automate?
                                                ❯ Web - web applications in the browser

                                               ? With which browser should we start?
                                                ❯◉ Chrome

                                               ? Which framework do you want to use?
                                                ❯ Mocha (https://mochajs.org/)

                                               ? Do you want to use Typescript to write tests? (y/N): N
                                               ? Do you want WebdriverIO to autogenerate some test files? (Y/n): Y
                                               ? What should be the location of your spec files? (C:\Users\Yudi 
                                                 Mulyadi\OneDrive\Documents\studywdio\wdio\test\specs\**\*.js) Enter
                                               ? Do you want to use page objects (https://martinfowler.com/bliki/PageObject.html)? (Y/n): Y
                                               ? Where are your page objects located? (C:\Users\Yudi Mulyadi\OneDrive\Documents\studywdio\wdio\test\pageobjects\**\*.js) Enter

                                               ? Which reporter do you want to use?
                                                ❯◉ spec

                                               ? Do you want to add a plugin to your test setup? tekan Space lalu Enter (tidak memilih apapun)

                                               ? Would you like to include Visual Testing to your setup? For more information see https://webdriver.io/docs/visual-testing(y/N): N

                                               ?Do you want to add a service to your test setup = karena tidak ada pilihan Chromedriver, tekan enter aja (tidak memilih apapun)

                                               ? Do you want me to run `npm install` (Y/n): Y
                                                    Installing packages using npm:
                                                    - @wdio/local-runner@latest
                                                    - @wdio/mocha-framework@latest
                                                    - @wdio/spec-reporter@latest


                                                    npm warn deprecated inflight@1.0.6: This module is not supported, and leaks memory. Do not use it. Check out lru-cache if you want a good and tested way to coalesce async requests by a key value, which is much more comprehensive and powerful.        
                                                    npm warn deprecated glob@8.1.0: Old versions of glob are not supported, and contain widely publicized security vulnerabilities, which have been fixed in the current version. Please update. Support for old versions may be purchased (at exorbitant rates) by contacting i@izs.me

                                                    added 72 packages, and audited 470 packages in 12s

                                                    114 packages are looking for funding
                                                    run `npm fund` for details

                                                    3 vulnerabilities (2 moderate, 1 high)

                                                    To address all issues (including breaking changes), run:
                                                    npm audit fix --force

                                                    Run `npm audit` for details.
                                                    ✔ Success!

                                                    Creating a WebdriverIO config file...
                                                    ✔ Success!

                                                    Autogenerate test files...
                                                    ✔ Success!

                                                    Adding "wdio" script to package.json
                                                    ✔ Success!

                                                    🤖 Successfully setup project at C:\Users\Yudi Mulyadi\OneDrive\Documents\studywdio\wdio 🎉

                                                    Join our Discord Community Server and instantly find answers to your issues or queries. Or just join and say hi 👋!
                                                    🔗 https://discord.webdriver.io

                                                    Visit the project on GitHub to report bugs 🐛 or raise feature requests 💡:
                                                    🔗 https://github.com/webdriverio/webdriverio

                                                    To run your tests, execute:
                                                    $ cd C:\Users\Yudi Mulyadi\OneDrive\Documents\studywdio\wdio
                                                    $ npm run wdio


#                                                   {) KETERANGAN:(}
                                                    Mengapa tidak memilih service?

                                                        Karena untuk automation web lokal di WDIO v9, konfigurasi minimal sudah cukup. Jika nanti memang diperlukan, kita bisa menambahkan service secara manual dengan:

                                                        npm install @wdio/local-runner

                                                        atau

                                                        npm install @wdio/browser-runner

                                                        tergantung konfigurasi project.

                                                        Yang ingin saya lihat setelah wizard selesai

                                                        Setelah instalasi selesai, jangan langsung menjalankan test.

                                                        Kirimkan isi dua file berikut:

                                                        package.json
                                                        wdio.conf.js atau wdio.conf.mjs

                                                        Dari situ saya akan memastikan konfigurasinya sudah benar untuk Chrome di Windows.

                                                        Saya punya saran yang akan membuat belajar jauh lebih mudah

                                                        Saya melihat Anda benar-benar ingin belajar WDIO dari nol, bukan sekadar menjalankan wizard.

                                                        Karena itu saya ingin mengubah sedikit pendekatannya:

                                                        Hari 1: Instalasi dan memahami struktur project.
                                                        Hari 2: Menulis test pertama sendiri (bukan contoh bawaan).
                                                        Hari 3: Locator (CSS, XPath, ID, dll.).
                                                        Hari 4: Page Object Model.
                                                        Hari 5: Automation login pada website sungguhan.

                                                        Dengan cara ini Anda tidak hanya bisa menjalankan WDIO, tetapi juga memahami bagaimana framework tersebut bekerja dan siap menggunakannya di proyek nyata.


# {(Command Terminal Bash)}
      Menjalankan perintah dengan hanya 1 file { $ npx wdio run wdio.conf.js --spec test/specs/login.e2e.js]
                                               { $ npx wdio run wdio.conf.mjs --spec test/specs/login.e2e.js]


      Menjalankan perintah dari file utama/induk (wdio.config.js) -> { $ npm run wdio }
[alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)


Jadi pertama:
    dari file package.json di bagian scrpt: "wdio": "wdio run ./wdio.conf.js" jadi perintah di terminal bashnya: $ npm run wdio (catatan: ini pake module ES)
                      $ npx wdio run wdio.conf.js

jadi Kedua:
    terminal membaca file 'wdio.conf.js' induknya karena setelan mesinnya dari sini ada:
        - menjalankannya dimana, misal: Local
        - mesin webnya pake apa, misal: Chrome atau Edge
        - induk filenya yang mana, misal: ./test/specs/test.e2e.js
        - dan settingan2 lainnya

Jadi Ketiga:
    Menjalankan skenario testnya didalam file test/specs/test.e2e.js (ini induk file keseluruhan test fitur/skenario bisa dimasukkan disini dengan format file.robot(kalau di robot frmaework)
    jadi bisa masukkan fitur login, register (all) dalam satu file ini yang mengambil dari file robot fitur lainnya

Jadi Keempat
    test/pageobjects/login.page.js (bisa dibilang file TestCase.robotnya kalau dirobotframework) jadi bisa ngambil gherkin fiturnya
    yang nantinya ngambil file variable2 lainnya atau resource.nya. misal:
        - resourec skenario login
        - skenario input field

Jadi Kelima
    ada file page.js
    dimana kalau dirobot itu GlobalKeyworad.resource (bisa dipanggil berulang) atau penyimpanan link web dan locator2nya ![alt text](image-5.png)

Jadi Keenam
    ada file secure.page.js ini dibuat otomatis oleh wdio.nya (Kalau di robot variable.resourcnya) ![alt text](image-6.png)

@@@@@@@ == Nah Kesimpulan alurnya seperti ini ![alt text](image-4.png) 


ini perintah menjalankan 1 skenario yaitu skenario/fitur login
    $ npx wdio run wdio.conf.js --test test/login.page.js

# {{{{{{Free Practie 1}]]]]
                  // --- ini code variabel dan pemanggilan yang salah---\\
                        const facebook = ('https://facebook.com')

                        describe('Google', () => {

                            it('Open Facebook', async () => {

                                await browser.url(facebook)

                            })

                        })

                  // --- Ini yang benar---\\
                        const facebook = 'https://facebook.com';      

                        describe('Facebook', () => {

                            it('Open Facebook', async () => {

                                await browser.url(facebook);

                            });

                        });

                        ket:
                        1. Membuat variabel facebook berisi alamat
                        2. Method url() digunakan untuk membuka website.
                        3. Mengubah nama 'describe' karena test membuka facebook, lebih baik supaya nama test sesuai dengan fungsinya.

                  // --- Versi yang lebih baik---\\\
                        const facebook = 'https://facebook.com';

                        describe('Facebook', () => {

                            it('Should open Facebook homepage', async () => {

                                await browser.url(facebook);

                                await expect(browser).toHaveTitle(expect.stringContaining('Facebook'));

                            });

                        });

                        ket:
                        1. Membuka Facebook.
                        2. Memastikan judul halaman mengandung kata Facebook.
                        3. Jika tidak sesuai, test akan gagal.

                                               