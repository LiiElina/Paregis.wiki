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
## Laika prognoze:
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

## Laika prognoze UPGRADE!
![](https://user-images.githubusercontent.com/47480984/56610017-315d7480-6617-11e9-8b76-a416c37f441d.png)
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
             <h1><div>  

           <!-- ________________________________-VirSraksti_________________--->

             <span style="text-align:left;">Laikapstakli sodien </span> 
             <span style="float:right;">Laikapstakli ritdienai   </span>

           </div></h1>



          <!-- ________________________________-prognoze rit/sodien_________________--->

            <h3><div>  
              <span style="text-align:left;">  Laiks bus {{nez}} tacu briziem bus nedaudz {{nez2}} </span> 
              <span style="float:right;">Laiks bus {{nez3}}, tacu briziem bus nedaudz {{nez4}}  </span>
            </div></h3>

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
## Horoskops:
![](https://user-images.githubusercontent.com/47480984/56610123-6e296b80-6617-11e9-9e3b-3524466ec5d3.png)
## Horoskops UPGRADE!
![](https://user-images.githubusercontent.com/47480984/56610446-15a69e00-6618-11e9-8da7-3ff192096891.png)
![](https://user-images.githubusercontent.com/47480984/56610540-57374900-6618-11e9-85c1-cd237658f989.png)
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

                <!--_______________________________________ forma, kur tiek ievadits horoskops_____________- -->

                <form action="{{ url_for('astotais') }}" method="post">
                  <input type="text" name="expression" />
                  <input type="submit" value="Ievadit" />
                </form>
            <br/>
 
                <!--_______________________________________ saraksta ar, kuram kas pieder_____________- -->
 
                  <h4>Ievadi <b>ciparu</b> atbilstosi horoskopam! </h4>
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
