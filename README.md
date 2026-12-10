# READMEÁSLAUG
## 1st Að búa til notendur
Þú býr til notendur með því að nota skipunina:
useradd -c "Hérna kemur fullt nafnið" -g allir(Grouppan sem allir eru í) -G Groupurnar sem þessi persóna ætlar að vera í,notaðukommu á milli ef það er meira en ein grouppa -s /bin/bash(Skelin sem við notum) -m(Býr til heimasvæði þeirra) -p Passwordið_Þeirra(Það má ekki nota íslenska stafi fyrir passwordið) fyrstanafnidtheirra(Má heldur ekki nota íslenska stafi fyrir þetta)

## 2nd Að læsa og ólæsa accounta
Þú læsir með því að nota skipunina:
usermod -L accountnafn

Þú ólæsir með því að nota skipunina:
usermod -U accountnafn
