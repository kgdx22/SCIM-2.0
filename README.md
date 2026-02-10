# SCIM-2.0

## Step 1 — Verify the SCIM endpoint is reachable (ngrok → FastAPI)
<img width="954" height="536" alt="scim6" src="https://github.com/user-attachments/assets/61c91d25-dda2-4fce-a4e5-cd4b17d1b1b8" />
<img width="947" height="530" alt="scim5" src="https://github.com/user-attachments/assets/8fc17b75-f492-44c6-a19c-bbc135c58125" />

Confirm the SCIM server is reachable over HTTPS before enabling provisioning in Entra.

---

## Step 2 — Configure Entra Enterprise App provisioning (Tenant URL + Bearer token)
<img width="959" height="539" alt="scim7" src="https://github.com/user-attachments/assets/3b070a00-9b32-4040-ac5a-f35c65c6d263" />
<img width="953" height="524" alt="scim1" src="https://github.com/user-attachments/assets/723b0dcc-e7e7-4114-94a5-cad5e98505c4" />

Set the SCIM base URL (`https://<ngrok-domain>/scim2`) and a bearer token so Entra can authenticate to the SCIM server.

---

## Step 3 — Confirm Entra is calling the SCIM server (ngrok Traffic Inspector)
<img width="959" height="533" alt="scim2" src="https://github.com/user-attachments/assets/a3247b44-41a9-4b4e-aa36-911ce9e981e7" />

Use ngrok Traffic Inspector to validate Entra → SCIM traffic is flowing end-to-end and requests are reaching the FastAPI server.

---

## Step 4 — Provision a user (Entra → SCIM Create)
<img width="956" height="497" alt="image" src="https://github.com/user-attachments/assets/36d1a48d-e8bf-4e87-b9b9-466d26da6f5d" />
<img width="958" height="499" alt="image" src="https://github.com/user-attachments/assets/4ef5da2b-c029-4059-97ae-754ef3aa03c0" />


Assign a user and run provisioning so Entra creates the user in the SCIM target (SCIM `POST /scim2/Users`).

---

## Step 5 — Update a user (Entra → SCIM PATCH)
<img width="960" height="540" alt="SCIM - create user result" src="https://github.com/user-attachments/assets/b5b2ba01-f07b-4cf5-bd2f-374117687606" />
<img width="955" height="534" alt="image" src="https://github.com/user-attachments/assets/92a9da8d-2fc6-410d-b2dc-5e91dcbdc5c9" />


Change user attributes in Entra and run provisioning again so Entra sends SCIM updates (SCIM `PATCH /scim2/Users/{id}`).

---

## Step 6 — Validate the user state returned by the SCIM server
<img width="960" height="540" alt="SCIM - patch update 2" src="https://github.com/user-attachments/assets/73b4b41f-c800-4494-adb7-4f594d3ace5f" />
<img width="960" height="540" alt="SCIM - patch update 1" src="https://github.com/user-attachments/assets/74a42e38-94cc-489d-a82d-8971d90af3fa" />

Confirm the SCIM server returns the user object with the expected attributes (`id`, `userName`, `active`, `emails`, `displayName`) after provisioning actions.

---

## Step 7 — What I accomplished
- Built a SCIM 2.0 server with FastAPI and exposed it securely via ngrok HTTPS.
- Configured Microsoft Entra ID Enterprise App provisioning using Bearer token auth.
- Validated Entra executes SCIM lifecycle calls against the SCIM server:
  - `GET /scim2/Users`
  - `POST /scim2/Users`
  - `PATCH /scim2/Users/{id}`
- Captured request/response evidence in ngrok for documentation and troubleshooting.
