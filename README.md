# task11
1
<img width="1859" height="1091" alt="image" src="https://github.com/user-attachments/assets/60e21483-1a44-4a3a-9516-d3c1ff363c60" />
2
<img width="1719" height="1098" alt="image" src="https://github.com/user-attachments/assets/b375d3ff-313a-437d-b965-9e22a9177c55" />
3
<img width="1795" height="1088" alt="image" src="https://github.com/user-attachments/assets/0415fbe2-9a73-4fc7-beeb-e664c16b4371" />
4
<img width="1670" height="1101" alt="image" src="https://github.com/user-attachments/assets/0a145b0f-d4c9-4d0d-b989-996b9a52fd76" />
5
<img width="1561" height="1099" alt="image" src="https://github.com/user-attachments/assets/2876782e-2e6a-4c29-a5bf-69c3b057d6ab" />
6
<img width="1487" height="1110" alt="image" src="https://github.com/user-attachments/assets/0c453d81-76de-4ec2-8ad0-c76d47f4931a" />
7
<img width="1699" height="1106" alt="image" src="https://github.com/user-attachments/assets/9c111f8f-26fe-4a6a-8637-27651fc54259" />
8
<img width="1444" height="1099" alt="image" src="https://github.com/user-attachments/assets/e3fd4a03-703b-4f43-b047-9283f1367c8e" />
9
<img width="1849" height="1098" alt="image" src="https://github.com/user-attachments/assets/51d385c8-650f-4abc-a56a-10ec6e4035d8" />
10
<img width="1748" height="1111" alt="image" src="https://github.com/user-attachments/assets/bfddd9ef-5b0b-4dee-9d9c-727e62a4dd36" />
11
<img width="1787" height="1083" alt="image" src="https://github.com/user-attachments/assets/82c169f4-7e29-4142-965d-79d0cfd90377" />
12
<img width="1859" height="1104" alt="image" src="https://github.com/user-attachments/assets/43da6002-0420-4cd3-b71d-1d8111ec986c" />
13
<img width="1788" height="1073" alt="image" src="https://github.com/user-attachments/assets/d6c3d34a-0ab3-413c-bd2e-5e0b0809338f" />
14
<img width="1511" height="1112" alt="image" src="https://github.com/user-attachments/assets/09b77390-f693-4ce1-bd39-33b90aa93bbe" />
15
<img width="1839" height="1084" alt="image" src="https://github.com/user-attachments/assets/e54e955a-6267-4965-8f61-08d438d6981f" />
16
<img width="1633" height="987" alt="image" src="https://github.com/user-attachments/assets/433941f7-bebb-4268-b56d-f945275374de" />
17
<img width="1633" height="947" alt="image" src="https://github.com/user-attachments/assets/9590107b-8ab0-42e1-b93f-0991d4412530" />
18
<img width="1767" height="1064" alt="image" src="https://github.com/user-attachments/assets/63ec515f-eacd-4dcd-b997-a61f08c7615f" />
19
<img width="1896" height="1101" alt="image" src="https://github.com/user-attachments/assets/7dade3da-66ef-485f-93ab-b557f693799a" />
20
<img width="1851" height="1104" alt="image" src="https://github.com/user-attachments/assets/67dd148e-aa1b-4018-a904-b7c026c09be2" />
21
<img width="1830" height="1079" alt="image" src="https://github.com/user-attachments/assets/c13787b9-6b5d-4958-8c31-74835f234c11" />
22
<img width="1656" height="1110" alt="image" src="https://github.com/user-attachments/assets/ccdec1e3-08ec-4313-a3e2-cffa3a8204c4" />
23
<img width="1837" height="1086" alt="image" src="https://github.com/user-attachments/assets/d823d464-ada5-41ae-b067-53fa3c0f9680" />
24
<img width="1768" height="1103" alt="image" src="https://github.com/user-attachments/assets/993048d2-5020-4fcf-8370-a2c1edc37dd7" />
25
<img width="1919" height="1088" alt="image" src="https://github.com/user-attachments/assets/f9894600-b080-4104-a1da-90e844d990a3" />
26
<img width="1795" height="1101" alt="image" src="https://github.com/user-attachments/assets/a9c40b11-21cb-4870-8c33-e6ea62330d39" />
27
<img width="1828" height="1087" alt="image" src="https://github.com/user-attachments/assets/66282ece-4bb8-464f-aaea-8619bf8933a5" />
28
<img width="1806" height="1098" alt="image" src="https://github.com/user-attachments/assets/b28a9aab-4ec2-42a2-b12f-0a37222e382d" />
29
<img width="1822" height="1110" alt="image" src="https://github.com/user-attachments/assets/ccc4e3db-c28b-4a74-9cb9-0c49ac4fd7a8" />
30
<img width="1750" height="1090" alt="image" src="https://github.com/user-attachments/assets/f74b8c80-86e6-400f-b753-a74de0d8d99d" />
31
<img width="1888" height="941" alt="image" src="https://github.com/user-attachments/assets/c192d7f4-6db1-4f0d-97b2-4dfd205d709c" />
32
<img width="1873" height="975" alt="image" src="https://github.com/user-attachments/assets/e21bf359-338b-4535-b4ca-89a097a13ca0" />
33(только на macOS)
#!/bin/bash

echo "Очистка CocoaPods..."

cd ios

# Удаляем старые файлы
rm -rf Pods
rm -rf Podfile.lock
rm -rf .symlinks
rm -rf Flutter/Flutter.framework
rm -rf Flutter/Flutter.podspec

# Очищаем кэш CocoaPods
pod cache clean --all

# Обновляем репозиторий
pod repo update

# Устанавливаем поды (с поддержкой Apple Silicon)
arch -x86_64 pod install

cd ..
34
<img width="1796" height="1108" alt="image" src="https://github.com/user-attachments/assets/65b42909-e4f2-40e5-94fa-218d7864f908" />
35
<img width="1841" height="946" alt="image" src="https://github.com/user-attachments/assets/502eddad-c17c-4d67-ba44-dc10fe2d2f24" />
36
platform :ios, '13.0'

target 'Runner' do
  use_frameworks! :linkage => :static
  use_modular_headers!

  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
end
37
<img width="1709" height="1047" alt="image" src="https://github.com/user-attachments/assets/d0b50f6e-d02f-449a-b73f-3428962bc5a0" />
38
<img width="1771" height="1111" alt="image" src="https://github.com/user-attachments/assets/a85bfc27-97f3-4b29-9d45-382466d31109" />
39
<img width="1874" height="996" alt="image" src="https://github.com/user-attachments/assets/889fa711-05e9-4d2a-bf38-9810124958c2" />
40
<img width="1881" height="929" alt="image" src="https://github.com/user-attachments/assets/5e70755d-272e-4756-811e-9fe966becbce" />
41
<img width="1908" height="1091" alt="image" src="https://github.com/user-attachments/assets/18e51ba4-2315-488f-b87d-af9354f838f3" />
42
<img width="1838" height="1101" alt="image" src="https://github.com/user-attachments/assets/fc37f680-aa63-406e-a3a9-841dfd84813f" />
43
<img width="1919" height="1098" alt="image" src="https://github.com/user-attachments/assets/1e27a766-b465-4e45-8ffa-d95a697a69dc" />
44
<img width="1871" height="1128" alt="image" src="https://github.com/user-attachments/assets/f58b2c18-d90f-4e84-9e9a-46681600fc7a" />
45
<img width="1673" height="1032" alt="image" src="https://github.com/user-attachments/assets/186facaa-e10f-41a5-9949-5578d9055918" />
46
<img width="1487" height="1138" alt="image" src="https://github.com/user-attachments/assets/5738f534-4799-44b0-91ea-0053ded413b8" />
47
<img width="1623" height="1110" alt="image" src="https://github.com/user-attachments/assets/2a55fb66-ae5a-483e-a8bc-0becf2847760" />
48
<img width="1843" height="1113" alt="image" src="https://github.com/user-attachments/assets/6f1a48f7-9787-4d8e-afb6-51daca9b9706" />
49
<img width="1511" height="1039" alt="image" src="https://github.com/user-attachments/assets/3af38bf2-ec8c-4c3b-a930-6b1ce3adfece" />
50
<img width="1843" height="1069" alt="image" src="https://github.com/user-attachments/assets/42dd62d0-97b8-4980-97ad-1e1482ed69f8" />

