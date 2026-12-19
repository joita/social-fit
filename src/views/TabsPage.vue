<template>
  <ion-page>
    <ion-tabs>
      <ion-router-outlet></ion-router-outlet>
      <ion-tab-bar slot="bottom">
        <ion-tab-button tab="tab1" href="/tabs/whiteboard">
          <ion-icon aria-hidden="true" :icon="clipboard" />
          <ion-label>white Board</ion-label>
        </ion-tab-button>

        <ion-tab-button tab="tab2" href="/tabs/profile">
          <ion-icon aria-hidden="true" :icon="person" />
          <ion-label>Profile</ion-label>
        </ion-tab-button>
        <ion-tab-button tab="tab3" href="/tabs/friends">
          <ion-icon aria-hidden="true" :icon="people" />
          <ion-label>Friends</ion-label>
        </ion-tab-button>
        <ion-tab-button tab="tab4" href="/tabs/notifications">
          <ion-icon aria-hidden="true" :icon="notifications" />
          <ion-label>Notifications</ion-label>
        </ion-tab-button>
      </ion-tab-bar>
    </ion-tabs>
  </ion-page>
</template>

<script setup lang="ts">
import { IonTabBar, IonTabButton, IonTabs, IonLabel, IonIcon, IonPage, IonRouterOutlet } from '@ionic/vue';
import {  clipboard, notifications, people, person } from 'ionicons/icons';
</script>
