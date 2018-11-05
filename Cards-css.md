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
