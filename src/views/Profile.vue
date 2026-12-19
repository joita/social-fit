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
        <ion-title>Profile</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Profile</ion-title>
        </ion-toolbar>
      </ion-header>
      
      <ion-card>
      <ion-card-header>
        <ion-card-subtitle>Profile Photo</ion-card-subtitle>
      </ion-card-header>

      <ion-card-content>
        <ion-avatar>
          <img alt="Silhouette of a person's head" src="https://ionicframework.com/docs/img/demos/avatar.svg" />
        </ion-avatar>
      </ion-card-content>
      <ion-button color="primary" fill="clear" expand="block">Change Photo</ion-button>
    </ion-card>

    <ion-card>  
      <ion-card-header>
        <ion-card-subtitle>User Information</ion-card-subtitle>
      </ion-card-header>
      <ion-card-content>
        <ion-grid :fixed="true">
          <ion-row>
            <ion-col size="3">Name</ion-col>
            <ion-col size="9">John Doe</ion-col>
          </ion-row>
          <ion-row>
            <ion-col size="3">Email</ion-col>
            <ion-col size="9">john.doe@example.com</ion-col>
          </ion-row>
          <ion-row>
            <ion-col size="3">Phone</ion-col>
            <ion-col size="9">9911044612</ion-col>
          </ion-row>
        </ion-grid>
      </ion-card-content>
      <ion-button color="primary" fill="clear" expand="block">Edit Information</ion-button>
    </ion-card>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonAvatar, 
         IonCard, IonCardContent, IonCardHeader, IonCardSubtitle, 
         IonButton, IonCol, IonGrid, IonRow } from '@ionic/vue';
</script>
<style scoped>
  ion-avatar {
    width: 120px;
    height: 120px;
    margin-left: auto;
    margin-right: auto;
  }
  ion-col {
    text-align: left;
  }
</style>
