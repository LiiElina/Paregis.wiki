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
### Vēlamais: 
Sataisīt avenes, lai tās strādā.
Tiek pievienots Pir kustības sensors un tas strādā.
Tiek papildināta darba dienasgrāmata.
Izveidot visas vai lielāko daļu lapu izmantojot html, lai vēlāk var šīs lapas likt avenē.

### Paveiktais:
#### Sākums veiksmes testiņam:
https://github.com/CodeHuntress/Paregis/issues/6
#### Sākuma lapa:
https://github.com/CodeHuntress/Paregis/issues/7

### 5.Ned 17.aprīlis - 24.aprīlis: HTML lapas.
### Vēlamais: Pabeigtas visas HTML lapas.
### Paveiktais:
![](https://user-images.githubusercontent.com/47480984/56370662-50699a00-6204-11e9-8c57-265b233c26ca.png)
![](https://user-images.githubusercontent.com/47480984/56370705-624b3d00-6204-11e9-991a-f2221bf7844b.png)
#### Laika prognoze:
https://github.com/CodeHuntress/Paregis/issues/5

    <!DOCTYPE html>
    <html>
      <head>
        <title>{{ title }}</title>
      
          <META HTTP-EQUIV="refresh" CONTENT="10">
      </head>
      <body>
        <center>   <h1>paregojums</h1> 

        <button type="button" onclick="alert('{{time}}')">Tavs paregojums!</button> </center>
    
      </body>
    </html>`

#### Laika prognoze(9.lapa) UPDATE!
https://github.com/CodeHuntress/Paregis/issues/5
    
    <!--LAPA, KURAA IR LAIKAPSTAAKLI  -->
    <!DOCTYPE html>
    <html>
      <head>
        <title>Devitais</title>
        <center><h1>Laikapstakli</h1></center>
      </head>
      <body>
        <br />
        <br />
        <br />
        <h1>
          <div>  
    <!-- ________________________________-VirSraksti_________________--->

        <span style="text-align:left;">Laikapstakli sodien </span> 
        <span style="float:right;">Laikapstakli ritdienai   </span>

          </div>
        </h1>

    <!-- ________________________________-prognoze rit/sodien_________________--->

        <h3>
          <div>  
            <span style="text-align:left;">  Laiks bus {{nez}} tacu briziem bus nedaudz {{nez2}} </span> 
            <span style="float:right;">Laiks bus {{nez3}}, tacu briziem bus nedaudz {{nez4}}  </span>
          </div>
        </h3>

        <br/>
        <br/>
 
    <!-- ________________________________-nakosa nedela_________________--->

        <div>
          <h1><center>Laikapstakli nakamajai nedelai</center></h1>
          <br />
          <h4><center>Laiks bus {{nez2}}, tacu briziem bus nedaudz {{nez3}}</center></h4>

        </div>

    <!--                                 ATPAKAL                -->
        
        <a href="http://192.168.43.169">Atpakal</a> 

      </body>
    </html>    
#### Horoskops:
https://github.com/CodeHuntress/Paregis/issues/4

    <!--ASTOTA LAPA, LAPA, KURAA TIEK IEVADIITS HOROSKOOPS UN TIEK "PAREGOTS" -->
    <!DOCTYPE html>
    <html>
      <head>
        <title>sodienas horoskops</title>
        <center><h1>Sodienas horoskops</h1></center>
      </head>
    <body>

      <br />
      <br />
      <br />
      <center>

    <!--______________________ forma, kur tiek ievadits horoskops_____________- -->

      <form action="{{ url_for('astotais') }}" method="post">
        <input type="text" name="expression" />
        <input type="submit" value="Ievadit" />
      </form>
      <br/>
 
    <!--______________________ saraksta ar, kuram kas pieder_____________- -->
 
      <h4>Ievadi <b>ciparu</b> atbilstosi horoskopam! </h
      <h3>1)------Auns</h3>
      <h3>2)------Versis</h3>
      <h3>3)------Dvini</h3>
      <h3>4)------Vezis</h3>
      <h3>5)------Lauva</h3>
      <h3>6)------Jaunava</h3>
      <h3>7)------Svari</h3>
      <h3>8)------Skorpions</h3>
      <h3>9)------Strelnieks</h3>
      <h3>10)-----Mezazis</h3>
      <h3>11)-----Udensvirs</h3>
      <h3>12)-----Zivis</h3>

      </center>

      <a href="http://192.168.43.169/">Atpakal</a> 
 
      </body>
    </html> 

.....

    <!--LAPA, KURAA TIEK PARAADIITS HOROSKOPS -->
    <!DOCTYPE html>
    <html>
    <head>
      <title>Page Title</title>
    </head>
    <body>

      <h1><center>Tavs paregojums</center></h1>
      <br/>
        <center><p>Tev {{pare}}</p><center>
      <br/>
      <br/>
        <a href="http://192.168.43.169/">Atpakal uz saakumu</a> 
    </body>
    </html> 

#### Main kods:
    <!--LAPA, KURAA NOTIKA TESTI UN TAMIIDZIIGAS LIETAS, LAPA, KURAA IR BILDE, SENSORU OUTPUTS UN KAUT KAADA PAREGOJUMA 
    FIGNA
        LAPA TIEK PAARLAADETA IK PEEC 10 SEKUNDEM :D
    -->

    <!DOCTYPE html>
      <head>
        <title>{{ title }}</title>
      
        <META HTTP-EQUIV="refresh" CONTENT="10">
      </head>
      <body>
   
      <center>   <h1>paregojums</h1> 
      
        <button type="button" onclick="alert('{{time}}')">Tavs paregojums!</button> </center>
        <p> <img src="{{url_for('static', filename='images/grupa.jpg')}}"></p>
     
        <h4>{{ jaa }} </h4>
          <a href="http://192.168.43.169/astotais">Astotais</a> 
          <a href="http://192.168.43.169:80/devitais">Devitais</a> 
    
      </body>
    </html>

### 6.Ned 24.aprīlis-1.maijs: Pabeidzam HTML lapas.
#### Vēlamais: Pabeidzam visas vajadzīgās HTML lapas. Ja viss tiek paveikts laikā sākam visu likt kopā.
#### Paveiktais:

### 7.Ned 1.maijs-8.maijs: 
#### Vēlamais: Liekam visu kopā. Pievienojam visus vajadzīgos sensorus un citas komponentes.
#### Paveiktais:

### 8.Ned 8.maijs-15.maijs:
#### Vēlamais: Pabeidzam.
#### Paveiktais:
