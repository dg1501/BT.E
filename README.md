## E. TRIỂN KHAI (LEVEL TEST) ỨNG DỤNG

---

### 1. CHUYỂN VÀO THƯ MỤC: ~/myapp

<img width="281" height="33" alt="{4914974D-F85B-44F7-9D54-E60E86D8BD77}" src="https://github.com/user-attachments/assets/64bb8b21-3584-44c7-86b1-a436917ba9dd" /></p>

### 2. CHẠY HỆ THỐNG BẰNG DOCKER COMPOSE

`docker compose up -d`

<img width="1091" height="130" alt="{59AC1CA5-AD65-4C79-AF63-BA0EC46E1D0F}" src="https://github.com/user-attachments/assets/40fd7a20-97e8-48eb-924d-c5a42e503221" /></p>

### 3. KIỂM TRA CÁC CONTAINER ĐANG CHẠY

`docker compose ps`

<img width="1108" height="175" alt="{767D2AB5-9C8D-413A-A4CA-32C53C9F19F4}" src="https://github.com/user-attachments/assets/1f0fb297-c92b-4da9-9520-14f1fd0b4093" /></p>

---> Nginx đang bị Restart 

Bước 1: Xem log

`docker logs mynginx`

<img width="983" height="540" alt="{1FF0D9D1-29EB-4CE2-8E14-DD118AD00E90}" src="https://github.com/user-attachments/assets/650fec4b-eeaf-48e2-83f4-0ddff9af161b" /></p>

Bước 2: Tìm lỗi 

- Nginx báo: `invalid port in upstream "myapi:9630:/funny" in /etc/nginx/nginx.conf:15`

<img width="769" height="154" alt="{07B4138B-E916-4A53-B05A-EAB36CF87D70}" src="https://github.com/user-attachments/assets/07becced-2e82-4d04-85f9-c7f1f7e489db" /></P>

- Sau khi sửa restart lại Nginx: `docker compose restart mynginx`

<img width="326" height="88" alt="{C926DE2C-F76D-46FB-A6BB-B8A4860C418B}" src="https://github.com/user-attachments/assets/e26c1e69-4dca-45e0-8d9d-ee0bc32c7b40" /></p>

----> Kiểm tra lại

<img width="1096" height="167" alt="{FFDA30FE-CA1B-4D47-A889-657E21491E51}" src="https://github.com/user-attachments/assets/1c826ab8-8d47-4909-bd02-266599939145" /></P.

### 4. KIỂM TRA TỪNG SERVICE ĐỘC LẬP QUA IP VÀ PORT

a) Nodered

<img width="1868" height="987" alt="{3C89A418-3B7D-4F2F-B35F-DE9B4660A864}" src="https://github.com/user-attachments/assets/4bb82c03-28df-4494-8785-1e3e816a99a4" /></p>

b) Nginx Web

<img width="1871" height="967" alt="{5B1505BB-225B-4229-91CF-96B2EE89AB1A}" src="https://github.com/user-attachments/assets/1dcf4c7f-9d1a-479c-b429-7722be01882f" /></p>

c) Flask API

<img width="1866" height="957" alt="{CF8533C1-BEA9-45FF-A072-1E2BD9E7E2FE}" src="https://github.com/user-attachments/assets/6ec73f2a-4ba9-4985-b3c7-5dc215617816" /></p>

### 5. TẠO API GET ĐƠN GIẢN TRONG NODE-RED

a) Kéo 3 Node (http in, function, http response)

<img width="1543" height="616" alt="{76AECF6F-EEC8-4217-B6F1-BD80366FD12F}" src="https://github.com/user-attachments/assets/c8cdbcda-dcac-431b-ace8-29328c79a390" /></p>

b) Cấu hình http in

- Method: GET

- URL: /hello

<img width="650" height="387" alt="{6CC125B8-81DE-4E97-9502-2B2473553957}" src="https://github.com/user-attachments/assets/75750d7a-0acc-4ad3-ba1c-2c28f1b7097f" /></p>

b) Cấu hình Node Function

<img width="845" height="481" alt="image" src="https://github.com/user-attachments/assets/e96a5a38-2be6-4fb4-85ad-334c6186e982" /></p>

----> DELOY

c) Test API Node-red trực tiếp

`http://172.24.250.160:1880/hello`

<img width="1869" height="963" alt="{47D2BDB8-A22B-4BDF-A441-013BF89A45D3}" src="https://github.com/user-attachments/assets/37191075-5f81-4360-b764-573837928017" /></p>

### 6. KIỂM TRA API QUA Nginx

a) Trường hợp A: /api đang trỏ sang Node-RED

`http://172.24.250.160/api`

<img width="1864" height="971" alt="image" src="https://github.com/user-attachments/assets/60b36d10-c623-4cba-ac6a-2c79aebf8e66" /></p>

b) Trường hợp B: /api đang trỏ sang Flask API

`http://172.24.250.160/api?name=Duong`

<img width="1865" height="962" alt="{12DDC7EE-3972-4576-9BD9-234913B19C09}" src="https://github.com/user-attachments/assets/8482cc63-a42b-448b-abda-ad26ede3d245" /></p>

### 7. SỬA: ./myweb/index.html ĐỂ DÙNG API ĐÃ KHAI BÁO PROXY_PASS

- Mở file: index.html

`nano ~/myapp/myweb/index.html`

<img width="1106" height="622" alt="{66D0A096-918F-4491-A79A-8E40CF765D97}" src="https://github.com/user-attachments/assets/421cfc5b-039d-4568-b267-f28e29de4256" />

---> Vì Dùng Flask (myapi) nên sửa thành như sau

<img width="886" height="493" alt="{9D28100E-B379-474F-A7D2-B9B72A28947B}" src="https://github.com/user-attachments/assets/98c99d3d-fba4-4be2-8908-0056e254a34e" /></p>

----

### Kết quả 

<img width="1869" height="972" alt="{B31856BD-C6DC-41CA-B438-DC4FEEF79CBB}" src="https://github.com/user-attachments/assets/6070eea6-8880-4b6f-a65c-e7b9bfdedbd4" /></p>

<img width="1349" height="701" alt="{C83AD774-241D-46E2-AD40-0407F0FCD81A}" src="https://github.com/user-attachments/assets/1898bd65-dc15-4ca5-aed5-b036800e848d" /></P>












