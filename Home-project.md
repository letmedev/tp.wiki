<h2>Organisation du projet</h2>

<h3>Sommaire</h3>

<ul>
     <li>
         <a href="#bdd">Base de données</a>
         <ul>
             <li>Type de connexion</li>
         </ul>
     </li>
     <li>
         <a href="#structure">Structure</a>
         <ul>
             <li><a href="#repository">Les repertoires</a></li>
             <li><a href="#model">Les models</a></li>
             <li><a href="#controller">Les controllers</a></li>
             <li><a href="#views">Les vues</a></li>
             <li><a href="#namespace">Les namespaces</a></li>
         </ul>
     </li>
     <li><a href=""></a></li>
     <li><a href=""></a></li>
</ul>
<hr />
<div id="bdd">
     <h4>Base de données</h4>
     <p>
        La base de données est heberger par Guillaume, les identifiants sont dans le fichier envoyer par email.
     </p>
     <h5>Type de connexion</h5>
     <p>
       Nous utiliserons PDO pour gérer la base de données
     </p>
</div>
<hr />
<div id="structure">
     <h4>Structure</h4>

     <h5 id="repository">Les repertoires</h5>
     <ul>
        <li>model</li>
        <li>controller</li>
        <li>view</li>
        <li>public</li>
           <ul>
               <li>css</li>
               <li>img</li>
           </ul>
     </ul>

     <h5 id="model">Les models</h5>
     <p>La nomenclature est: nom_du_models(pluriel)Model.php</p>
     <ul>
         <li>superModel.php</li>
     </ul>
     <ul>
        <li>membresModel.php</li>
        <li>sallesModel.php</li>
        <li>produitsModel.php</li>
        <li>promotionsModel.php</li>
        <li>commandesModel.php</li>
        <li>details_commandesModel.php</li>
        <li>avisModel.php</li>
        <li>newslettesModel.php</li>
     </ul>

     <h5 id="controller">Les controllers</h5>
     <p>La nomenclature est: nom_du_controllers(pluriel)Controller.php</p>
     <ul>
        <li>superController</li>
     </ul>
     <ul>
        <li>membresController.php</li>
        <li>sallesController.php</li>
        <li>produitsController.php</li>
        <li>promotionsController.php</li>
        <li>commandesController.php</li>
        <li>details_commandesController.php</li>
        <li>avisController.php</li>
        <li>newslettesController.php</li>
     </ul>

     <h5 id="views">Les vues</h5>
     <p>La nomenclature est: nom_de_la_vues(pluriel)Views.php</p>
     <ul>
        <li>membresViews.php</li>
        <li>sallesViews.php</li>
        <li>produitsViews.php</li>
        <li>promotionsViewsphp</li>
        <li>commandesViews.php</li>
        <li>details_commandesViews.php</li>
        <li>avisViews.php</li>
        <li>newslettesViews.php</li>
     </ul>

     <h5 id="namespace">Les namespaces</h5>
     <p>La nomenclature est: </p>
     <ul>
        <li>membresViews.php</li>
        <li>sallesViews.php</li>
        <li>produitsViews.php</li>
        <li>promotionsViewsphp</li>
        <li>commandesViews.php</li>
        <li>details_commandesViews.php</li>
        <li>avisViews.php</li>
        <li>newslettesViews.php</li>
     </ul>

</div>













