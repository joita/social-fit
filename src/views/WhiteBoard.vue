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
        <ion-title>Workout The Day</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Workout The Day</ion-title>
        </ion-toolbar>
      </ion-header>
      
      <ion-card>
        <img alt="Silhouette of mountains" src="https://images.ctfassets.net/0k812o62ndtw/kOozcyS9Qi9DCwrfoEWfM/40cdd85bdf0711fd2d3de3e84b32fd50/BackToGymSWEATf1f07a7f6f79e7b8807d2436a6ae8e8b.jpg?w=1024&q=85" />
        <ion-card-header>
          <ion-card-title>Sweaty Monday</ion-card-title>
          <ion-card-subtitle>22 Enero 2026</ion-card-subtitle>
        </ion-card-header>
        <ion-card-content>
          Here's a small text description for the card content. Nothing more, nothing less.
        </ion-card-content>
        <ion-button color="success" fill="clear" expand="block">View More</ion-button>
      </ion-card>
      <ion-card>
        <img alt="Silhouette of mountains" src="https://www.hussle.com/blog/wp-content/uploads/2020/12/Gym-structure-1080x675.png" />
        <ion-card-header>
          <ion-card-title>Sweaty Monday</ion-card-title>
          <ion-card-subtitle>22 Enero 2026</ion-card-subtitle>
        </ion-card-header>
        <ion-card-content>
          Here's a small text description for the card content. Nothing more, nothing less.
        </ion-card-content>
        <ion-button color="success" fill="clear" expand="block">View More</ion-button>
      </ion-card>
      <ion-card>
        <img alt="Silhouette of mountains" src="https://cdn.media.amplience.net/i/thegymgroup/The_Gym_Group_Asset-Generic-Member_Doing_Deadlifts_With_A_Personal_Trainer_At_A_Small_Gym_Class?fmt=auto&h=364&w=630&sm=c&qlt=default&$qlt$&$poi$" />
        <ion-card-header>
          <ion-card-title>Sweaty Monday</ion-card-title>
          <ion-card-subtitle>22 Enero 2026</ion-card-subtitle>
        </ion-card-header>
        <ion-card-content>
          Here's a small text description for the card content. Nothing more, nothing less.
        </ion-card-content>
        <ion-button color="success" fill="clear" expand="block">View More</ion-button>
      </ion-card>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, 
        IonCard, IonCardContent, IonCardHeader, IonCardSubtitle, 
        IonCardTitle, IonButton  } from '@ionic/vue';
</script>
