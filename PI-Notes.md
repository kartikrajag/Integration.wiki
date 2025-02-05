## How to View Mapping
For outbound Invoice from SAP to Tradeshift EDI message (YTS1) - truncate leading zeros for invoice number.
IDOC Details : iDOC type Invoice02
![image](https://github.com/user-attachments/assets/95538921-b0cb-4b83-b244-bd48b174ba47)
![image](https://github.com/user-attachments/assets/b07925cb-cc78-406c-9e55-008a64814d7c)
iDOC Segments where we see leading zeros is in segment eE1EKD02=> BELNR  ( some have some do not)
![image](https://github.com/user-attachments/assets/55518e39-fc73-4261-b1c9-c0da4d34c711)
![image](https://github.com/user-attachments/assets/21ba2e5f-6a48-4c5f-9756-e0bca492de01)
![image](https://github.com/user-attachments/assets/eb8cea92-e141-4e8f-a230-095a2c1ca766)

If we want to remove leading zeros in middleware: now login into middleware PI:
To change mappings => first login to ESR
![image](https://github.com/user-attachments/assets/a8e24b1d-8d0d-4020-be77-5910af639c9b)







