<style>
  ion-title.title-large {
    font-size: 1.7em;
  }

  ion-title {
    --color: #000;
  }
</style>
<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Friends</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Friends</ion-title>
        </ion-toolbar>
      </ion-header>

      <ion-card>
    <ion-card-header>
      <ion-card-subtitle>List of your friends</ion-card-subtitle>
    </ion-card-header>
    <ion-card-content>
      <ion-searchbar show-clear-button="always" value="Always Show"></ion-searchbar>
      <ion-list>
        <ion-item>
          <ion-avatar slot="start">
            <img alt="Silhouette of mountains" src="https://ionicframework.com/docs/img/demos/thumbnail.svg" />
          </ion-avatar>
          <ion-label>Juan Perez</ion-label>
        </ion-item>

        <ion-item>
          <ion-avatar slot="start">
            <img alt="Silhouette of mountains" src="https://ionicframework.com/docs/img/demos/thumbnail.svg" />
          </ion-avatar>
          <ion-label>Cristiano Ronaldo</ion-label>
        </ion-item>

        <ion-item>
          <ion-avatar slot="start">
            <img alt="Silhouette of mountains" src="https://ionicframework.com/docs/img/demos/thumbnail.svg" />
          </ion-avatar>
          <ion-label>Lionel Messi</ion-label>
        </ion-item>

        <ion-item lines="none">
          <ion-avatar slot="start">
            <img alt="Silhouette of mountains" src="https://ionicframework.com/docs/img/demos/thumbnail.svg" />
          </ion-avatar>
          <ion-label>Didier Drogba</ion-label>
        </ion-item>
      </ion-list>
    </ion-card-content>
  </ion-card>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonList, IonItem, IonAvatar,
         IonCard, IonCardContent, IonCardHeader, IonCardSubtitle, IonSearchbar 
        } from '@ionic/vue';
</script>
<style scoped>
  ion-item {
    --padding-start: 0;
    --inner-padding-top: 10px;
  }
</style>
