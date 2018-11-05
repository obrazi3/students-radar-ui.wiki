<style>
.cards-wrapper {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-evenly;
}

.cards-wrapper mat-card {
  display: flex;
  flex-direction: column;
  box-sizing: border-box;
  margin-top: 16px;
  padding: 32px;
  max-width: 400px;
}

.cards-wrapper mat-card:nth-child(2n + 1) mat-card-content {
  margin-top: 0;
}

.cards-wrapper mat-card:nth-child(2n + 1) .img-wrapper {
  flex-grow: 1;
}

.cards-wrapper mat-card:nth-child(2n) mat-card-content {
  flex-grow: 1;
}

.cards-wrapper mat-card-content {
  margin-top: 16px;
  line-height: 1.5;
}

.cards-wrapper mat-card-subtitle {
  margin-bottom: 32px;
}

.cards-wrapper img {
  width: 100%;
  margin: 0;
}

.cards-wrapper mat-card-footer {
  display: flex;
  justify-content: space-evenly;
  margin: 16px 0 0;
}


@media only screen and (max-width: 1400px) {
  .cards-wrapper {
    justify-content: space-between;
  }
  .cards-wrapper mat-card {
    flex-basis: calc(100%/3 - 16px * 2 / 3);
    max-width: none;
  }
}

@media only screen and (max-width: 960px) {
  .cards-wrapper mat-card {
    flex-basis: calc(100%/2 - 16px / 2);
  }
  .cards-wrapper mat-card:last-child {
    margin-left: auto;
    margin-right: auto;
  }
}

@media only screen and (max-width: 500px) {
  .cards-wrapper mat-card {
    padding: 16px;
    flex-basis: 100%;
  }
}

</style>
<div class='cards-wrapper'>
    <mat-card>
      <mat-card-title>Card Title 1</mat-card-title>
      <mat-card-subtitle>Sub title lorem</mat-card-subtitle>
      <mat-card-content>Lorem ipsum dolor sit amet consectetur adipisicing elit. Obcaecati nesciunt nihil repellat sed molestias neque tempora saepe alias odio voluptate. Consectetur non suscipit et debitis quam aut, quis quia cum omnis repellat, iusto aliquid ex porro.</mat-card-content>
      <div class='img-wrapper'><img src='https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/6/2017/11/04133712/waterfall.jpg' /></div>
      <mat-card-footer>
        <button mat-button color='primary'>ACCEPT</button>
        <button mat-button color='warn'>CANCEL</button>
      </mat-card-footer>
    </mat-card>
    <mat-card>
      <mat-card-title>Card Title sit amet 2</mat-card-title>
      <mat-card-subtitle>Sub title ipsum dolor</mat-card-subtitle>
      <div class='img-wrapper'><img src='https://upload.wikimedia.org/wikipedia/commons/thumb/3/36/Hopetoun_falls.jpg/1200px-Hopetoun_falls.jpg' /></div>
      <mat-card-content>Lorem ipsum dolor sit amet consectetur adipisicing elit. Odio quod autem ea modi dignissimos reiciendis maiores iusto tempora alias eaque. Lorem ipsum dolor sit amet consectetur adipisicing elit.</mat-card-content>
      <mat-card-footer>
        <button mat-button color='primary'>ACCEPT</button>
        <button mat-button color='warn'>CANCEL</button>
      </mat-card-footer>
    </mat-card>
    <mat-card>
      <mat-card-title>Card Title hello 3</mat-card-title>
      <mat-card-subtitle>Sub title</mat-card-subtitle>
      <mat-card-content>Lorem ipsum dolor sit amet consectetur adipisicing elit. Unde, enim repudiandae? Porro expedita quis quam, autem nostrum eius doloremque, voluptate enim fugit facilis earum voluptatibus dicta nemo in dolorem, officia fuga sapiente dolor inventore provident reprehenderit blanditiis. Ipsam, explicabo minus! Atque maxime reiciendis unde dolorem.</mat-card-content>
      <div class='img-wrapper'><img src='http://croatia.hr/sites/default/files/styles/image_full_width/public/2017-08/02_01_slide_nature.jpg?itok=ItAHmLlp' /></div>
      <mat-card-footer>
        <button mat-button color='primary'>ACCEPT</button>
        <button mat-button color='warn'>CANCEL</button>
      </mat-card-footer>
    </mat-card>
  </div>