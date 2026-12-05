---
title: Глоссарий
slug: glossary
lastmod: 2026-10-04
show_lastmod: 1
description: "Перечень терминов, связанных с SSL/TLS-сертификатами, HTTPS и безопасностью в сети, используемый Let's Encrypt."
---


<!--
Note for translators:

- Usage of the "def" macro (in other languages than English):
{% def
    id="a unique id for anchor - the SAME than for english. will be prefixed by `def-`"
    name="The term to define (optional if english or abbr is provided)"
    abbr="an acronym (optional)"
    english="the english term (optional - if present the abbr is in english too)" %}}
        the definition
{% /def %}

- Check the javascript console for errors.

- Automatic titles on definition's link cuts everything after the last point (to remove source links)

-->

{{% def id="AIA" name="Authority Information Access" abbr="AIA" %}} [Расширение](#def-extension) для сертификата, указывающее [user-agent](#def-user-agent) на способ получения информации об издателе [сертификата](#def-certificate). Как правило, оно указывает на [URI издателя](#def-CAI). {{% /def %}}

{{% def id="ACME" name="Automatic Certificate Management Environment" abbr="ACME" abbr_first="1" %}} Протокол, реализованный [Let's Encrypt](#def-LE). Программное обеспечение, поддерживающее этот протокол, может использовать его для запроса [сертификата](#def-leaf) у Let's Encrypt. [ACME RFC](https://tools.ietf.org/html/rfc8555) - [Википедия](https://en.wikipedia.org/wiki/Automated_Certificate_Management_Environment) {{% /def %}}

{{% def id="ACME-client" name="ACME Client" %}} Программа, способная связываться с сервером ACME для запроса [сертификата](#def-leaf). {{% /def %}}

{{% def id="ACME-server" name="ACME Server" %}} ACME-совместимый сервер, который может генерировать [сертификаты](#def-leaf). Программное обеспечение Let's Encrypt, [Boulder](#def-boulder), совместимо с ACME, [с некоторыми расхождениями](https://github.com/letsencrypt/boulder/blob/main/docs/acme-divergences.md). {{% /def %}}

{{% def id="boulder" name="Boulder" %}} Программное обеспечение, реализующее ACME, разработанное и используемое [Let's Encrypt](#def-LE). [GitHub](https://github.com/letsencrypt/boulder) {{% /def %}}

{{% def id="BRs" name="Baseline Requirements" abbr="BRs" %}} Набор технических и нормативных требований для центров сертификации. Поскольку все основные [программы корневых сертификатов](#def-root-program) включают базовые требования, центры сертификации должны соблюдать эти требования, чтобы пользоваться доверием большинства браузеров. {{% /def %}}

{{% def id="CAA" name="Certificate Authority Authorization" abbr="CAA" abbr_first="1" %}} DNS-запись, указывающая на то, какие [центры сертификации](#def-CA) могут выпускать сертификаты для соответствующего доменного имени. Записи CAA проверяются центрами сертификации, а не браузерами. [Let's Encrypt](#def-LE) [поддерживает записи CAA](/docs/caa) в соответствии с [базовыми требованиями](#def-BRs). - [Википедия](https://en.wikipedia.org/wiki/DNS_Certification_Authority_Authorization) {{% /def %}}

{{% def id="CNAME" name="Canonical Name record" abbr="CNAME" %}} DNS-запись, которая соотносит одно доменное имя с другим и обычно упоминается как Canonical Name. [Википедия](https://en.wikipedia.org/wiki/CNAME_record) {{% /def %}}

{{% def id="CA" name="Certificate Authority" abbr="CA" %}} Организация, которая выпускает [сертификаты](#def-leaf). [Let's Encrypt](#def-LE) является центром сертификации. [Википедия](https://en.wikipedia.org/wiki/Certificate_authority) {{% /def %}}

{{% def id="CAI" name="CA Issuers" %}} Часть поля [AIA](#def-AIA), содержащая информацию об издателе [сертификата](#def-leaf). Оно может быть полезно, когда [веб-сервер](#def-web-server) не предоставляет доверенной [цепочки сертификатов](#def-chain). {{% /def %}}

{{% def id="certificate" name="Certificate" %}} Файл в [определенном формате](#def-X509), который содержит публичный ключ и другую информацию, описывающую в каких случаях необходимо использовать этот публичный ключ. Наиболее распространенным типом сертификата является [сертификат конечной сущности](#def-leaf). Также есть [промежуточные](#def-intermediate) и [корневые](#def-root) сертификаты. {{% /def %}}

{{% def id="extension" name="Certificate extension" %}} В сертификатах большинство полей определяется расширениями. Например, [Subject Alternative Names](#def-SAN) и [AIA](#def-AIA) являются расширениями. Механизм расширений позволяет создавать новые поля, которые не являются частью оригинального стандарта [X.509](#def-X509). {{% /def %}}

{{% def id="CABF" name="CA/Browser Forum" %}} Добровольное объединение удостоверяющих центров, разработчиков браузеров, операционных систем и других приложений, поддерживающих PKI. CA/Browser Forum публикует [Базовые требования](#def-BRs). [Let's Encrypt](#def-LE) является участником CA/Browser Forum. [Википедия](https://en.wikipedia.org/wiki/CA/Browser_Forum) {{% /def %}}

{{% def id="chain" name="Certificate chain" %}} Список [промежуточных сертификатов](#def-intermediate), который позволяет [user-agent](#def-user-agent) понять, может ли он доверять конечному субъекту или [конечному сертификату](#def-leaf), связывая его с [корневым сертификатом](#def-root) в своем [хранилище сертификатов](#def-store). Заметка: цепочка не всегда уникальна, и когда веб-сайт предоставляет цепочку сертификатов, ведущую к одному корню, user-agent может решить использовать другую цепочку для подтверждения сертификата. [Википедия](https://en.wikipedia.org/wiki/Public_key_certificate) {{% /def %}}

{{% def id="CP" name="Certificate Policy" abbr="CP" %}} Именованный набор правил, определяющий применимость сертификата к определенному сообществу и/или классу приложений, для которых установлены общие требования к безопасности. Конкретные детали выпуска изложены в документе [CPS](#def-CPS). Документы CP и CPS могут быть объединены в один документ. [Объединённый документ CP/CPS организации ISRG](/repository#isrg-certificate-policy) - [RFC 3647](https://tools.ietf.org/html/rfc3647) - [Википедия](https://en.wikipedia.org/wiki/Certificate_policy) {{% /def %}}

{{% def id="CPS" name="Certification Practice Statement" abbr="CPS" %}} Описание процедур, применяемых удостоверяющим центром при выдаче, управлении, отзыве, а также продлении или смене ключей сертификатов. CPS должна соответствовать связанной с ней [политике сертификации](#def-CP). Документы CP и CPS могут быть объединены в один документ. [Объединённый документ CP/CPS организации ISRG](/repository#isrg-certificate-policy) - [RFC 3647, раздел 3.4](https://tools.ietf.org/html/rfc3647#section-3.4) - [Википедия](https://en.wikipedia.org/wiki/Certification_Practice_Statement) {{% /def %}}

{{% def id="critical" name="Critical extension" %}} Сертификат может содержать [расширения](#def-extension), обозначенные "критическими". Это означает, что программное обеспечение должно отклонить сертификат, если оно не понимает, как обрабатывать такое расширение. Это позволяет внедрять новые расширения, важные с точки зрения безопасности, без создания рисков для устаревшего программного обеспечения. {{% /def %}}

{{% def id="CRL" name="Certificate Revocation List" abbr="CRL" %}} Способ информирования [user-agent](#def-user-agent) о статусе [отзыва](#def-revocation) [сертификата](#def-leaf). Это список серийных номеров всех отозванных сертификатов от центра сертификации, подписанный самим центром сертификации. [Википедия](https://en.wikipedia.org/wiki/Certificate_revocation_list) {{% /def %}}

{{% def id="CSR" name="Certificate Signing Request" abbr="CSR" %}} Подписанный файл, содержащий в себе информацию, необходимую [центру сертификации](#def-CA) для генерации сертификата. Для [Let's Encrypt](#def-LE) актуальна такая информация, как [Common Name](#def-CN), [Subject Alternative Names](#def-SAN) и Subject Public Key Info. Обычно [пользовательские приложения](#def-ACME-client) автоматически генерируют CSR для пользователя, но хостинг-провайдер или устройство также могут сгенерировать CSR. [Википедия](https://en.wikipedia.org/wiki/Certificate_signing_request) {{% /def %}}

{{% def id="store" name="Certificate Store" %}} Хранилище сертификатов содержит список доверенных [корневых сертификатов](#def-root). Операционные системы (например, Windows, Android или Debian) и [веб-браузеры](#def-web-browser) (например, Firefox) поддерживают хранилище сертификатов. Браузеры без него полагаются на хранилище сертификатов операционной системы. [Сертификаты](#def-leaf), предоставленные [Let's Encrypt](#def-LE), являются [надежными для большинства хранилищ сертификатов](/certificates). {{% /def %}}

{{% def id="subject" name="Certificate subject" %}} Поле сертификата "Subject" указывает на то, к чему относится сертификат. Оно часто содержит в себе такие поля, как [Common Name](#def-CN), Country и Organization. {{% /def %}}

{{% def id="CT" name="Certificate Transparency" abbr="CT" %}} Для повышения безопасности сертификаты (или [предсертификаты](#def-precertificate)) должны быть опубликованы в журнале Certificate Transparency: https://www.certificate-transparency.org/. [Let's Encrypt](#def-LE) создает и публикует [предсертификаты](#def-precertificate), а в последующий [сертификат](#def-leaf) включает список [SCT](#def-SCT) для предсертификата. Некоторые [браузеры](#def-web-browser), например Google Chrome, требуют наличия этого проверяемого обещания (SCT) для проверки сертификата. [Википедия](https://en.wikipedia.org/wiki/Certificate_Transparency) {{% /def %}}

{{% def id="CT-log" name="Certificate Transparency Log" %}} Компонент [Certificate Transparency](#def-CT), который принимает сертификаты и [предсертификаты](#def-precertificate) и внедряет их в постоянный, проверяемый и публично доступный список. {{% /def %}}

{{% def id="CN" name="Common Name" abbr="CN" %}} Часть поля [Subject](#def-subject) сертификата, описывающая, к чему относится сертификат. Для [корневых](#def-root) и [промежуточных](#def-intermediate) сертификатов это понятное для человека название [центра сертификации](#def-CA). Для [конечных сертификатов](#def-leaf) это одно из доменных имен сертификата. Заметка: Размер Common Name ограничен 64 символами. Это устаревший метод обозначения доменного имени, к которому относится сертификат, поскольку текущие стандарты ожидают, что программное обеспечение проверяет только поле [Subject Alternative Name](#def-SAN) для определения применимости сертификата. {{% /def %}}

{{% def id="cross-signing" name="Cross Signing" %}} Издаваемый сертификат может быть подписан более, чем одним [корневым](#def-root), возможно, от разных центров сертификации. Когда один центр сертификации подписывает сертификат другого, это называется перекрестной подписью. {{% /def %}}

{{% def id="DANE" name="DNS-based Authentication of Named Entities" abbr="DANE" %}} Механизм, использующий DNS для указания того, как проверить подлинность представленного [сертификата](#def-leaf) или ключа шифрования.  [Википедия](https://en.wikipedia.org/wiki/DNS-based_Authentication_of_Named_Entities) {{% /def %}}

{{% def id="DNSSEC" name="Domain Name System Security Extensions" abbr="DNSSEC" %}} Механизм, используемый для криптографической аутентификации DNS ответов. Для того чтобы DNSSEC заработал, его должны внедрить операторы доменов верхнего уровня (TLD), владельцы доменных имен и рекурсивные резолверы. В настоящее время уровень внедрения остается довольно низким. [Википедия](https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions) {{% /def %}}

{{% def id="DV" name="Domain-validated certificate" %}} [Сертификат](#def-leaf), контроль над которым был подтвержден при помощи доменного имени (но не личности запрашивающей организации). [Let's Encrypt](#def-LE) выпускает только DV сертификаты (не [OV](#def-OV) или [EV](#def-EV)): [FAQ](/docs/faq) - [Википедия](https://en.wikipedia.org/wiki/Domain-validated_certificate) {{% /def %}}

{{% def id="ECDSA" name="Elliptic Curve Digital Signature Algorithm" abbr="ECDSA" abbr_first="1" %}} Алгоритм создания цифровой подписи, использующий [криптографию на эллиптических кривых](#def-ECC). [Википедия](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm). [Let's Encrypt](#def-LE) поддерживает ECDSA. {{% /def %}}

{{% def id="ECC" name="Elliptic Curve Cryptography" abbr="ECC" %}} Тип криптографии с открытым ключом, основанный на эллиптических кривых. ECC использует ключи меньшего размера по сравнению с криптографией, не основанной на эллиптических кривых, при этом обеспечивается эквивалентный уровень безопасности. [Cloudflare](https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/) - [Википедия](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography) {{% /def %}}

{{% def id="EV" name="Extended Validation" abbr="EV" %}} Способ проверки сертификата, когда [центр сертификации](#def-CA) выполнил проверку юридического лица, владеющего веб-сайтом. Они содержат информацию об этом юридическом лице. Уровень контроля от [центра сертификации](#def-CA) более строгий, чем для [OV](#def-OV) сертификатов. [Let's Encrypt](#def-LE) не выпускает EV сертификаты. [Википедия](https://en.wikipedia.org/wiki/Extended_Validation_Certificate) {{% /def %}}

{{% def id="FQDN" name="Fully qualified domain name" abbr="FQDN" %}} Полное доменное имя веб-сайта. Например, `www.example.com` является *FQDN*. {{% /def %}}

{{% def id="intermediate" name="Intermediate certificate" %}} Сертификат, подписанный [корневым](#def-root) или другим промежуточным сертификатом и способный подписывать другие сертификаты. Такие сертификаты используются для подписания конечных сертификатов, сохраняя закрытый ключ корневого сертификата вне сети. Промежуточные сертификаты входят в [цепочки сертификатов](#def-chain). [Википедия](https://en.wikipedia.org/wiki/Public_key_certificate#Types_of_certificate) {{% /def %}}

{{% def id="IDNA" name="Internationalized Domain Names for Applications" abbr="IDNA" %}} См. [интернационализированные доменные имена](#def-IDN). {{% /def %}}

{{% def id="IDN" name="Internationalized Domain Name" abbr="IDN" %}} Доменное имя, содержащее символы, отличные от `a`-`z`, `0`-`9` и дефиса (`-`). Они могут, например, содержать символы арабского, китайского, кириллического, тамильского, еврейского или латинского алфавитов — в том числе с диакритическими знаками или лигатурами. Закодированное представление домена IDN начинается с `xn--`. IDN поддерживаются сервисом [Let's Encrypt](#def-LE): https://letsencrypt.org/2016/10/21/introducing-idn-support.html. [Википедия](https://en.wikipedia.org/wiki/Internationalized_domain_name) - [RFC 5890](https://tools.ietf.org/html/rfc5890) - [RFC 5891](https://tools.ietf.org/html/rfc5891) {{% /def %}}

{{% def id="ISRG" name="Internet Security Research Group" abbr="ISRG" %}} Организация, управляющая [Let's Encrypt](#def-LE): [https://www.abetterinternet.org/about/](https://www.abetterinternet.org/about/). [Википедия](https://en.wikipedia.org/wiki/Internet_Security_Research_Group) {{% /def %}}

{{% def id="issuer" name="Certificate issuer" %}} Поле сертификата "Issuer" указывает на то, каким сертификатом был подписан этот сертификат. Например, поле "Issuer" сертификата Let's Encrypt может быть следующего вида: "Issuer: C = US, O = Let's Encrypt, CN = Let's Encrypt Authority X3". Оно часто содержит такие поля, как [Common Name](#def-CN), Country и Organization. Поле сертификата "Issuer" всегда совпадает с полем [Subject](#def-subject) какого-либо другого сертификата. Для [самоподписанных](#def-self-signed) сертификатов, например, [корневых](#def-root), поле "Issuer" будет совпадать с полем "Subject". Термин "issuer" также может быть использован для обозначения сертификатов, которые используются для подписания других сертификатов ([промежуточных](#def-intermediate) или корневых), или организации, выпускающей сертификаты.{{% /def %}}

{{% def id="key-pair" name="Key-pair" %}} Комбинация приватного и публичного ключей, используемых для подписи и шифрования. Публичный ключ зачастую встроен в сертификат, а приватный ключ хранится отдельно и должен держаться в секрете. В зависимости от приложения пара ключей может быть использована для шифрования и дешифрования, подписи или подтверждения подписи, а также для подтверждения вторичных ключей. [Википедия](https://en.wikipedia.org/wiki/Public-key_cryptography) {{% /def %}}

{{% def id="leaf" name="Leaf certificate (end-entity certificate)" %}} Чаще всего это сертификат, подписанный [промежуточным](#def-intermediate) сертификатом, действительный для набора доменных имен и не способный подписывать другие сертификаты. Этот тип сертификата запрашивается [ACME клиентами](#def-ACME-client) и используется [веб-серверами](#def-web-server). [Википедия](https://en.wikipedia.org/wiki/Public_key_certificate#End-entity_or_leaf_certificate) {{% /def %}}

{{% def id="LE" name="Let's Encrypt" abbr="LE" %}} [Центр сертификации](#def-CA), управляемый [ISRG](#def-ISRG). [Википедия](https://en.wikipedia.org/wiki/Let%27s_Encrypt) {{% /def %}}

{{% def id="mixed-content" name="Mixed content" %}} Когда веб-страница, работающая по протоколу HTTPS, загружает вспомогательные ресурсы (JavaScript, CSS или изображения) по HTTP. [Браузеры](#def-web-browser) могут блокировать смешанный контент или помечать страницу как менее безопасную, если на ней присутствует такой контент: https://developer.mozilla.org/en-US/docs/Web/Security/Mixed_content. Чтобы устранить проблему смешанного контента, веб-разработчик должен изменить страницы сайта так, чтобы все ресурсы использовали HTTPS-адреса. [Инструменты разработчика](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_are_browser_developer_tools), встроенные в браузеры, можно использовать для того, чтобы выяснить, какие именно ресурсы вызывают проблемы со смешанным контентом. {{% /def %}}

{{% def id="OCSP" name="Online Certificate Status Protocol" abbr="OCSP" abbr_first="1" %}} Метод проверки статуса [отзыва](#def-revocation) [сертификата](#def-leaf). Другими словами, это способ узнать у [Центра Сертификации](#def-CA) должен ли сертификат считаться недействительным, даже если его срок действия еще не истек. Такой запрос может негативно влиять на приватность, потому что он позволяет центру сертификации и интернет-провайдеру напрямую увидеть, кто какой сайт посещает. [Let's Encrypt](#def-LE) больше не предоставляет услуг по OCSP. [Википедия](https://en.wikipedia.org/wiki/Online_Certificate_Status_Protocol) {{% /def %}}

{{% def id="OCSP-must-staple" name="OCSP Must-Staple" %}} Расширение [сертификата](#def-leaf), информирующее [браузер](#def-web-browser), что [веб-сервер](#def-web-server) с данным сертификатом должен использовать [OCSP stapling](#def-OCSP-stapling). Его использование требует от веб-сервера проверки актуального статуса [отзыва](#def-revocation) [сертификата](#def-leaf) при каждом соединении, что делает отзыв более надежным. [Let's Encrypt](#def-LE) больше не поддерживает это расширение. [RFC 7633](https://tools.ietf.org/html/rfc7633) {{% /def %}}

{{% def id="OCSP-stapling" name="OCSP stapling" %}} Способ позволяющий [веб-серверу](#def-web-server) отправить [браузеру](#def-web-browser) [OCSP-ответ](#def-OCSP), подписанный [центром сертификации (CA)](#def-CA). Благодаря этому браузеру не приходится отправлять отдельный OCSP-запрос в центр сертификации, что повышает скорость работы и уровень конфиденциальности. Также известно как расширение TLS Certificate Status Request. Обратите внимание, что [Let's Encrypt](#def-LE) не поддерживает OCSP. [Википедия](https://en.wikipedia.org/wiki/OCSP_stapling) [Cloudflare](https://blog.cloudflare.com/high-reliability-ocsp-stapling/) {{% /def %}}

{{% def id="OID" name="Object identifier" abbr="OID" %}} являются уникальными числовыми идентификаторами, стандартизированными Международным Союзом Телекоммуникаций (ITU) и ISO/IEC. OID используются в сертификатах для определения расширений, полей или утверждений о политике. Интернет стандарты, а также [политика сертификации](#def-CP) и [регламент сертификации](#def-CPS), определяют порядок использования OID. [Википедия](https://en.wikipedia.org/wiki/Object_identifier) {{% /def %}}

{{% def id="OV" name="Organization Validation" abbr="OV" %}} Сертификаты, для которых [CA](#def-CA) проверил юридическое лицо — [абонента](#def-subscriber). Они содержат информацию об этом юридическом лице. [Let's Encrypt](#def-LE) не выпускает OV сертификаты. [Википедия](https://en.wikipedia.org/wiki/Public_key_certificate#Organization_validation) {{% /def %}}

{{% def id="pem" name="PEM file (.pem)" %}} Формат для криптографической информации (изначально определённый в составе интернет стандартов Privacy Enhanced Mail, предназначенных для обеспечения безопасности электронной почты). PEM документ может содержать такую ​​информацию, как закрытый ключ, открытый ключ или цифровой сертификат. Эти файлы начинаются с "-\-\-\--BEGIN " и далее — тип данных. [Википедия](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail) {{% /def %}}

{{% def id="pfx" name="Personal Information Exchange Files (.pfx)" %}} Файл, который может содержать [конечный сертификат](#def-leaf), [цепочку](#def-chain) вплоть до корневого, а также закрытый ключ, соответствующий конечному сертификату. См. также https://en.wikipedia.org/wiki/PKCS_12. [Microsoft Hardware Dev Center](https://docs.microsoft.com/en-us/windows-hardware/drivers/install/personal-information-exchange---pfx--files) {{% /def %}}

{{% def id="precertificate" name="Precertificate" %}}Предсертификаты являются частью [прозрачности сертификатов](#def-CT). Предсертификат — это копия [сертификата](#def-leaf), который удостоверяющий центр намерен выпустить; в него добавлено [критическое](#def-critical) расширение (poison extension), призванное предотвратить принятие такого предсертификата программным обеспечением, используемым в реальных условиях. CA отправляет предсертификат в [CT-логи](#def-CT-log) в обмен на [SCT](#def-SCT). Поскольку предсертификат не идентичен соответствующему ему сертификату, в CT-журналах могут оказаться и тот, и другой. [RFC 6962, раздел 3.1](https://tools.ietf.org/html/rfc6962#section-3.1) {{% /def %}}

{{% def id="profile" name="Profile" %}} Профиль — это набор свойств, которые влияют как на проверку сертификата, так и на его итоговое содержимое. См. [документацию по профилям](/docs/profiles), где приведено описание каждого профиля, указано, на что он влияет, и объяснено, как его выбрать. {{% /def %}}

{{% def id="HPKP" name="HTTP Public Key Pinning" abbr="HPKP" %}} Механизм безопасности, который предписывает браузеру требовать, чтобы [цепочка сертификатов](#def-chain) сайта при последующих загрузках содержала определённые открытые ключи. Chrome внедрил этот механизм для защиты от компрометации CA, однако он приводил к сбоям в работе сайтов, в связи с чем в Chrome решили [отказаться от него и удалить](https://groups.google.com/a/chromium.org/forum/#!topic/blink-dev/he9tr7p3rZ8). [Википедия](https://en.wikipedia.org/wiki/HTTP_Public_Key_Pinning) {{% /def %}}

{{% def id="PSL" name="Public Suffix List" abbr="PSL" %}} Список *Public Suffixes*, поддерживаемый организацией Mozilla, определяет, для каких интернет-доменов различные субъекты могут регистрировать поддомены. Например, в списке указано, что `com` и `co.uk` являются публичными суффиксами, хотя `co.uk` не относится к доменам верхнего уровня (TLD). Веб-браузеры используют этот список, помимо прочего, для того, чтобы предотвратить обмен файлами cookie между сайтами, которые, по всей вероятности, управляются разными организациями. [Let's Encrypt](#def-LE) также использует этот список для расчёта лимитов: [/docs/rate-limits](/docs/rate-limits). https://publicsuffix.org/ {{% /def %}}

{{% def id="relying-party" name="Relying Party" %}} Человек, полагающийся на информацию в сертификате. Например, кто-то, посещающий сайт по HTTPS, является таким человеком. {{% /def %}}

{{% def id="revocation" name="Revocation" %}} Сертификат действителен до момента истечения его срока действия или отзыва [Центром Сертификации](#def-CA). Сертификат может быть отозван по различным причинам, например, из-за компрометации приватного ключа. Браузеры могут проверить, отозван ли сертификат, используя [CRL](#def-CRL) или более новые методы, такие как [CRLite](https://github.com/mozilla/crlite/) и [CRLSets](https://dev.chromium.org/Home/chromium-security/crlsets). Обратите внимание, что во многих ситуациях [отзыв не работает](https://www.imperialviolet.org/2011/03/18/revocation.html). [/docs/revoking](/docs/revoking) {{% /def %}}

{{% def id="root" name="Root certificate" %}} [Самоподписанный](#def-self-signed) сертификат, контролируемый [центром сертификации](#def-CA), используемый для подписи [промежуточных](#def-intermediate) сертификатов и включенный в [хранилище сертификатов](#def-store). [Википедия](https://en.wikipedia.org/wiki/Root_certificate) {{% /def %}}

{{% def id="root-program" name="Root Program" %}} Правила организации, используемые для определения того, какие сертификаты хранить в [хранилище сертификатов](#def-store) и, соответственно, какие центры сертификации являются доверенными для программного обеспечения. {{% /def %}}

{{% def id="RSA" abbr="RSA" %}} Алгоритм с открытым ключом, используемый для шифрования и цифровой подписи сертификатов. [Википедия](https://ru.wikipedia.org/wiki/RSA) {{% /def %}}

{{% def id="self-signed" name="Self-signed certificate" %}} Сертификат, подписанный собственным приватным ключом и имеющий одинаковые поля [Subject](#def-subject) и [Issuer](#def-issuer). Самоподписанным сертификатам доверяют только благодаря предварительным договоренностям в физическом мире — например, включению в [список доверенных корневых сертификатов](#def-store). [Корневые сертификаты](#def-root) являются самоподписанными. [Википедия](https://en.wikipedia.org/wiki/Self-signed_certificate) {{% /def %}}

{{% def id="SNI" name="Server Name Indication" abbr="SNI" %}} Поле, которое [user agent](#def-user-agent) отправляет [серверу](#def-web-server) во время [TLS](#def-TLS) рукопожатия и содержащее в себе доменное имя, к которому необходимо подключиться. Оно позволяет серверу ответить с соответствующим [сертификатом](#def-leaf), когда несколько доменных имен расположены за одним IP-адресом. Веб-сервер может отправить разные сертификаты и показать различный контент в зависимости от имени, которое было запрошено клиентом в SNI. SNI отправляется незашифрованным, но новое TLS расширение, [Encrypted Client Hello (ECH)](https://en.wikipedia.org/wiki/Server_Name_Indication#Encrypted_Client_Hello), шифрует его. [Википедия](https://en.wikipedia.org/wiki/Server_Name_Indication) {{% /def %}}

{{% def id="SCT" name="Signed Certificate Timestamp" abbr="SCT" %}} Подписанное, поддающееся проверке обязательство опубликовать сертификат в [CT-журнале](#def-CT-log). Браузеры, обеспечивающие соблюдение [CT](#def-CT), проверяют наличие SCT в сертификате сайта или в процессе [TLS](#def-TLS) рукопожатия и отказываются подключаться к сайтам, которые не соответствуют их требованиям к регистрации (логированию). Это повышает вероятность обнаружения поддельных или неточных сертификатов. https://www.certificate-transparency.org/how-ct-works {{% /def %}}

{{% def id="SSL" name="Secure Sockets Layer" abbr="SSL" abbr_first="1" %}} Старое название [TLS](#def-TLS), которое до сих пор часто используется. {{% /def %}}

{{% def id="staging" name="Staging" %}} [Let's Encrypt](#def-LE) предоставляет тестовый API, чтобы можно было проверять запросы на получение сертификатов, не расходуя рабочие лимиты. По умолчанию браузеры и другие клиенты *не* доверяют сертификатам, выданным в тестовой среде. Тестовую среду следует использовать для тестирования, отладки и разработки клиентов ACME. [/docs/staging-environment](/docs/staging-environment) {{% /def %}}

{{% def id="SAN" name="Subject Alternative Name" abbr="SAN" %}} Поле [сертификата](#def-leaf), которое указывает на список допустимых для сертификата доменных имен. Это поле заменяет [Common Name](#def-CN), которое теперь используется только в целях совместимости. Один сертификат может содержать много значений SAN и быть действительным для множества доменных имен. [Wikipedia](https://en.wikipedia.org/wiki/Subject_Alternative_Name) [/docs/profiles/#max-names](/docs/profiles/#max-names) {{% /def %}}

{{% def id="subscriber" name="Subscriber" %}} Человек или организация, запрашивающие сертификат. {{% /def %}}

{{% def id="TLD" name="Top-Level Domain" abbr="TLD" %}} Высший уровень в иерархии Системы Доменных Имен (DNS). Включает в себя национальные домены верхнего уровня (ccTLDs), например, `.de` (Германия) или `.cn` (Китай) и общие домены верхнего уровня (gTLDs), например, `.com` или `.org`. [Википедия](https://en.wikipedia.org/wiki/Top-level_domain) {{% /def %}}

{{% def id="TLS" name="Transport Layer Security" abbr="TLS" abbr_first="1" %}} Протокол, используемый HTTPS для шифрования и аутентификации посещений веб-страниц. {{% /def %}}

{{% def id="TLSA" abbr="TLSA" %}} Часть протокола [DANE](#def-DANE), специально предназначенная для проверки подлинности соединений [TLS](#def-TLS). {{% /def %}}

{{% def id="UCC" name="Unified Communications Certificate" abbr="UCC" %}} Описание сертификата, содержащего несколько [альтернативных имен субъекта (Subject Alternative Names, SANs)](#def-SAN). {{% /def %}}

{{% def id="web-browser" name="Web Browser" %}} [Пользовательский агент](#def-user-agent) используемый для отображения веб-страниц. Примеры: *Mozilla Firefox*, *Google Chrome* или *Safari*. [Википедия](https://ru.wikipedia.org/wiki/%D0%91%D1%80%D0%B0%D1%83%D0%B7%D0%B5%D1%80) {{% /def %}}

{{% def id="user-agent" name="User Agent" %}} Программное обеспечение, способное взаимодействовать с [веб-сервером](#def-web-server). Пример: [веб-браузер](#def-web-browser) или [cURL](https://ru.wikipedia.org/wiki/CURL).{{% /def %}}

{{% def id="web-server" name="Web server" %}} Программное обеспечение, обслуживающее веб-страницы (или, в широком смысле, аппаратный сервер, на котором они размещены). [Википедия](https://en.wikipedia.org/wiki/Web_server) {{% /def %}}

{{% def id="wildcard" name="Wildcard Certificate" %}} Сертификаты, действительные для поддоменов на один уровень ниже. Например, сертификат, содержащий [SAN](#def-SAN) для `*.example.com` действителен для `blog.example.com` и `www.example.com`, но **не** для `bork.bork.example.com` или `example.com`. Вместо поддомена указывается символ звездочки (*). [Let's Encrypt](#def-LE) [предоставляет такие сертификаты с марта 2018 года](https://community.letsencrypt.org/t/acme-v2-and-wildcard-certificate-support-is-live/55579). [Википедия](https://en.wikipedia.org/wiki/Wildcard_certificate) {{% /def %}}

{{% def id="X509" abbr="X.509" %}} Стандарт, определяющий формат сертификатов с открытым ключом. [Википедия](https://en.wikipedia.org/wiki/X.509) {{% /def %}}

{{% renderglossary %}}

<link rel="stylesheet" href="/css/glossary.css">
<script src="/js/glossary.js" async></script>
