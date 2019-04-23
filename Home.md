# Paregis
Komanda - Elīna, Karīna, Mārtiņš

![](https://user-images.githubusercontent.com/47480984/55467090-34ada380-5609-11e9-97b7-c92313499587.jpg)
## Ideja:
kas līdzīgs spēlei (testa lapa), kur spēlētājs iet cauri vairākām lapām, uzdevumiem iegūst 'pareģojumus' un saņem 'outputs' ar diodēm u.tml.
## Mērķis:
izveidot mājas lapu izmantojot Raspberry Pi3. Lapu veidojot cenšamies to izveidot dinamisku, dizaina ziņā pievilcīgu. Lapa paredzēta kā spēle vai brīvā laika kavēklis ar dažādiem jautājumiem, sensoriem, diodēm, vairākiem input veidiem. 
## Plāns pa nedēļām:
### 1.Ned 20.Marts - 27.Marts 
#### Vēlamais rezultāts:
Sapratīsim, kas ir tas ko mēs taisam. 
Sameklēsim visu kas mums vajadzīgs, lai to paveiktu.
#### Paveiktais:
Mēs izveidojām grupu.
Vienojāmies par gala produktu- kas tas būs, ko tas darīs, kā tas izskatīsies.
Sākām strādāt pie darba dienasgrāmatas.
Sadalījām darba pienākmus.
  ### 2.Ned 27.marts - 3.aprīlis: Sākam veidot lapas, aptuvenu dizainu. 
#### Vēlamais:
Pierakstos izveidojam VĒLAMO dizainu, kuru pēc tam īstenosim.
#### Paveiktais:
Izveidojām HTML lapu uz avenes caur flask, kurā atrodas poga, kuru nospiežot
Tiek parādīts paziņojums ar kādu vārdu no listes, python skriptā izmantojot random.
Tika pievienota funkcija lapai, ka tā tiek pārlādēta ik pēc x sekundēm.
https://github.com/CodeHuntress/Paregis/tree/master/Pogas

    from flask import Flask, render_template


    app = Flask(__name__)
    import random 
    siti = ["karoti", "amuru", "fizikas bibeli", "depresiju"]


    @app.route("/")
    def hello():
  
   
       templateData = {
     
          'time': random.choice(siti)
          }
       return render_template('main.html', **templateData)



   

    if __name__ == "__main__":
       app.run(host='0.0.0.0', port=80, debug=True)


### 3.Ned 3.aprīlis - 10.aprīlis: HTML mokaps, darba dienasgrāmata, GitHub.
#### Vēlamais:
Tiek strādāts pie HTML mokapa.
Tiek papildināta jeb izveidota darba diensagrāmata.
Tiek apgūtas vairākas funkcijas un iespējas, ko piedāvā GitHubs.
Attāluma sensors.
Titullapa mājas lapai.
#### Paveiktais:
Ir izveidots HTML mokaps.
Pievienojām daļēji strādājošu Pir kustību sensoru.
![](https://user-images.githubusercontent.com/47480984/55888729-94332280-5bb8-11e9-9265-dbbbf8504490.png)
Papildinājām dienasgrāmatu.

### 4.Ned 10.aprīlis - 17.aprīlis: Pir kustības sensors, Raspberry pi, darba dienasgrāmata.
#### Vēlamais: 
Sataisīt avenes, lai tās strādā.
Tiek pievienots Pir kustības sensors un tas strādā.
Tiek papildināta darba dienasgrāmata.
Izveidot visas vai lielāko daļu lapu izmantojot html, lai vēlāk var šīs lapas likt avenē.

### Paveiktais:
## Sākums veiksmes testiņam:
![](https://user-images.githubusercontent.com/47480984/56266661-6fc5d180-60f5-11e9-8c98-fa66790fbda3.png)
## Sākuma lapa:
![](https://user-images.githubusercontent.com/47480984/56269468-668c3300-60fc-11e9-8859-79eaaa254af3.png)
![](https://user-images.githubusercontent.com/47480984/56370662-50699a00-6204-11e9-8c57-265b233c26ca.png)
## Laika prognoze (8.Lapa):
![](https://user-images.githubusercontent.com/47480984/56370603-2e701780-6204-11e9-9414-09f7841879f5.png)
![](https://user-images.githubusercontent.com/47480984/56370705-624b3d00-6204-11e9-991a-f2221bf7844b.png)
       
        <!DOCTYPE html>
           <head>
              <title>{{ title }}</title>
      
      
      
              <META HTTP-EQUIV="refresh" CONTENT="10">
           </head>

           <body>
   
   
   
           <center>   <h1>paregojums</h1> 
      
      
      <button type="button" onclick="alert('{{time}}')">Tavs paregojums!</button> </center>
    
   </body>
</html>`

## Laika pronoze(8.Lapa) UPGRADE!
![](https://user-images.githubusercontent.com/47480984/56610017-315d7480-6617-11e9-8b76-a416c37f441d.png)

