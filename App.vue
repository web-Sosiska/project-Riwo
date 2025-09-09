<script setup>
import { ref, toDisplayString, onMounted, onUnmounted } from 'vue';
//import HelloWorld from './components/HelloWorld.vue'
//import TheWelcome from './components/TheWelcome.vue'
const opened = ref(false)

const isScreenLarge = ref(window.innerWidth >= 1440)

const checkScreenSize = () => {
  isScreenLarge.value = window.innerWidth >= 1440
}

onMounted(() => {
  window.addEventListener('resize', checkScreenSize)
})

onUnmounted(() => {
  window.removeEventListener('resize', checkScreenSize)
})
</script>





<template>
  <div v-if="isScreenLarge">
    <div class="banner-content">
      <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="126px" height="40px" />
      <div Class="Executor">
      <div Class="Text-executor">Я исполнитель</div></div>
      <div class="FAQ">
      <div Class="Text-FAQ">FAQ</div></div>
      <div class="Blog">
      <div Class="Text-Blog">Блог</div></div>
      <div class="Icon-telegram">
      <div class="ask-question">
      <div class="ask-question-text">Задать вопрос</div></div>
      <img alt="Tg" class="logo-icon" src="./assets/TelegramLogo.svg" width="16px" height="16px"></div>
      <div class="Icon-user">
      <div class="order">
      <div class="ask-order-text">Создать заказ</div></div>
      <img alt="US" class="logo-icon" src="./assets/User.svg" width="16px" height="16px"></div>
      <div class="Icon-entrance">
      <div class="entrance">
      <div class="ask-entrance-text">Вход</div></div>
      <img alt="Entrance" class="logo-icon" src="./assets/Door.svg" width="16px" height="16px"></div>
  </div>
  <img alt="Vue logo" class="R" src="./assets/Rectangle 14.svg"/>
  <div class="screen">
  <div class="text">
    <div class="specialists">
      <div class="Text-specialists">16 756 специалистов ждут ваших заданий</div>
    </div>
   <div class="first-blok-second-blok">
      <div class="first-blok">
          <div class="Text-how">
          <div class="style-text">КАК</div>
        </div>
      </div>
      <div class="icon">
          <img alt="Entrance" class="style-figma" src="./assets/Frame 2085662963.svg" width="100px" height="100px">
      </div>
      <div class="second-blok">
        <div class="Text-outstaffing">
          <div class="style-text">аутстаффинг,</div>
          <div></div>
        </div>
      </div>
</div>
      <div class="third-blok">
        <img alt="Entrance" class="style-figma" src="./assets/Frame 2085662963 (1).svg">
        <div class="Text-only-better">
          <div class="style-text">только лучше</div>
        </div>
        <div></div>
        <img alt="Entrance" class="style-man" src="./assets/Frame 2085662964.svg">
      </div>
      <div class="It">Лучшие ИТ-специалисты для усиления команды теперь здесь, но без цепочки партнёров и многократных наценок</div>
</div>
  <div class="choose-specialist">
    <div class="icon-specialist">
      <div class="Text-specialist">Подобрать специалиста</div>
    </div>
    <img alt="US" class="logo-icon" src="./assets/User.svg" width="16px" height="16px">
  </div>
  <div class="Product">
    <div><img  src="./assets/image 669.svg"></div>
    <div><img alt="US" class="Product-week" src="./assets/image 669.svg"></div>
  </div>
  <div class="Collaboration">
    <div class="Text-Collaboration">Среди наших специалистов профессионалы из таких компаний как:</div>
    <div></div>
  </div>

  </div>
  </div>
<div v-else>
      <div class="banner-content">
      <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="126px" height="40px"/>
      <div class="banner-frameandicon" style="justify-content: flex-end;">
      <div class="banner-frame3" @click="opened = !opened">
<div v-if="opened" style="display: flex; justify-content: center; align-items: center;">
  <div class="banner-icon-cross"></div>
  <div class="banner-icon-cross rotated"></div>
</div>
<div v-else> <div class="banner-icon"></div>
            <div class="banner-icon"></div>
            <div class="banner-icon"></div>
</div>
</div>
  </div>
    </div>
    <div v-if="opened">
    <div class="rightright-banner">
      <div class="Text">
      <div Class="Executor">
      <div Class="Text-executor">Я исполнитель</div></div>
      <div class="FAQ">
      <div Class="Text-FAQ">FAQ</div></div>
      <div class="Blog">
      <div Class="Text-Blog">Блог</div></div>
    </div>
  <div class="Icon-text">
      <div class="Icon-telegram">
      <div class="ask-question">
      <div class="ask-question-text">Задать вопрос</div></div>
      <img alt="Tg" class="logo-icon" src="./assets/TelegramLogo.svg" width="16px" height="16px"></div>
      <div class="Icon-user">
      <div class="order">
      <div class="ask-order-text">Создать заказ</div></div>
      <img alt="US" class="logo-icon" src="./assets/User.svg" width="16px" height="16px"></div>
      <div class="Icon-entrance">
      <div class="entrance">
      <div class="ask-entrance-text">Вход</div></div>
      <img alt="Entrance" class="logo-icon" src="./assets/Door.svg" width="16px" height="16px"></div>
      </div>
  </div>
</div>
<div v-else @click="opened = !opened"></div>
<div class="screen">
  <div class="text">
    <div class="specialists">
      <div class="Text-specialists">16 756 специалистов ждут ваших заданий</div>
    </div>
    <div class="Autfasting">
      <div class="first-blok">
          <div class="Text-how">
          <div class="style-text">КАК</div>
        </div>
        <div class="icon">
          <img alt="Entrance" class="style-figma" src="./assets/Frame 2085662963.svg">
        </div>
      </div>
      <div class="second-blok">
        <img alt="Entrance" class="style-figma" src="./assets/Frame 2085662963 (1).svg">
        <div class="Text-outstaffing">
          <div class="style-text">аутстаффинг,</div>
          <div></div>
        </div>
      </div>
      <div class="third-blok">
        <div class="Text-only-better">
          <div class="style-text">только лучше</div>
        </div>
        <div></div>
        <img alt="Entrance" class="style-man" src="./assets/Frame 2085662964.svg">
      </div>
    </div>
    <div class="It">Лучшие ИТ-специалисты для усиления команды теперь здесь, но без цепочки партнёров и многократных наценок</div>
  </div>
  <div class="choose-specialist">
    <div class="icon-specialist">
      <div class="Text-specialist">Подобрать специалиста</div>
    </div>
    <img alt="US" class="logo-icon" src="./assets/User.svg" width="16px" height="16px">
  </div>
  <div class="Product">
    <div><img  src="./assets/image 669.svg"></div>
    <div><img alt="US" class="Product-week" src="./assets/image 669.svg"></div>
  </div>
  <div class="Collaboration">
    <div class="Text-Collaboration">Среди наших специалистов профессионалы из таких компаний как:</div>
    <div></div>
  </div>
</div>
</div>
</template>

<style scoped-head>
.banner-content 
{
    padding: 12px 16px;
    display: flex;
    justify-content: space-between;
    @media (min-width: 1440px)  
    {
     padding: 16px 24px;
     justify-content: flex-start;
    }
}
.banner-frameandicon 
{  
    display: flex;
    justify-content: flex-end;
}
.banner-frame3 
{ 
    height: 40px;
    width: 40px;
    border-top-left-radius: 999px;
    border-bottom-right-radius: 999px;
    border-bottom-left-radius: 999px;
    background: var(--Primary-color-dark-2, #204389);
    display: flex;
    justify-content: center; 
    align-items: center;
    position: relative;     
}
.banner-icon 
{
    margin: 3px 0;
    border-radius: 2px;
    background: var(--Icon-Write, #ffffff);
    width: 15px;
    height: 1px;
}
.banner-icon-cross 
{
    border-radius: 2px;
    background: var(--Icon-Mrite, #ffffff);
    width: 15px;
    height: 1px;
    transform: rotate(45deg);
    transition: transform 0.10s linear;
    position: absolute;
}
.rotated 
{
    transform: rotate(315deg);

}
</style>
<style scoped-right-banner>
.Executor
{
    margin: 6px;
    height: 40px;
    width: 155px;
    padding-left:20px;
    padding-right:20px;
    padding-bottom:8px;
    padding-top:8px;
    @media (min-width: 1440px)  
    {
     margin: 0;
     margin-left: 300px;
    }
}
.FAQ
{
    margin: 6px;
    height: 40px;
    width: 70px;
    padding-left:20px;
    padding-right:20px;
    padding-bottom:8px;
    padding-top:8px;
    @media (min-width: 1440px)  
    {
     margin: 0;
    }
}
.Blog
{
    margin: 6px;
    height: 40px;
    width: 77px;
    padding-left:20px;
    padding-right:20px;
    padding-bottom:8px;
    padding-top:8px;
    @media (min-width: 1440px)  
    {
     margin: 0;
     margin-right: 135px;
    }
}
.rightright-banner
{
    padding-left: 24px;
    padding-right: 24px;
    padding-top: 99.5px;
    height: 575px;
    max-height: 700px;
    width: 100%;
    max-width: 242px;
    border-bottom-left-radius: 999px;
    background-color: #ffffff; 
    border: 1px solid #f1f1f1ef; 
    position: absolute; 
    right: 0;
     /*   @media (min-width: 768px) and (max-width: 1023px) 
        {
        width: 242px;
        height: 1023px;
        }*/
        /*@media (min-width: 768px) and (orientation: landscape) {
        width: clamp(242px, 40vw, 242px);
        height: clamp(575px, 70vh, 1024px);*/
    
        @media (min-width: 768px) and (orientation: landscape) 
        {
        width: 242px;
        height: clamp(575px, 100vh, 700px); 
        padding-top: 100px; 
            display: flex;
            justify-content: center; 
            align-items: center;
        }
}
.text
{
    margin-bottom: 40px;
    height: 168px;
    width: 194px;
    background-color: white; 
}
.Icon-text
{
    margin-top: 40px;
    height: 168px;
    width: 194px;
}
.ask-question
{
    border-radius: 999px;
    background: #ffffff;
    height: 40px;
    width: 156px;
    padding-left:20px;
    padding-right:20px;
    padding-bottom:8px;
    padding-top:8px;
    border: 1px solid #008BED;

}
.Icon-telegram
{
    background: #008BED;
    height: 40px;
    width: 194px;
    border-radius: 999px;
    margin: 6px;
    display: flex;
    @media (min-width: 1440px)  
    {
     margin: 0;
     margin-right: 16px;
    }
}
.Icon-user
{
    background: #FDC500;
    height: 40px;
    width: 194px;
    border-radius: 999px;
    margin: 6px;
    display: flex;
    @media (min-width: 1440px)  
    {
     margin: 0;
     margin-right: 6px;
    }
}
.Icon-entrance

{
    background: #FDC500;
    height: 40px;
    width: 100%;          
    max-width: 194px;     
    border-radius: 999px;
    margin: 6px;
    display: flex;
    
    @media (min-width: 1440px)  
    {
        max-width: 116px;
        margin: 0;
        margin-left: 6px;
    }
}
.order
{
    border-radius: 999px;
    background: var(--Primary-color-dark-2, #204389);
    height: 40px;
    width: 156px;
    padding-left:20px;
    padding-right:20px;
    padding-bottom:8px;
    padding-top:8px;
}
.entrance
{
    border-radius: 999px;
    background: var(--Primary-color-dark-2, #204389);
    height: 40px;
    max-width: 156px;
    width: 100%;
    padding-left:20px;
    padding-right:20px;
    padding-bottom:8px;
    padding-top:8px;
    @media (min-width: 1440px)  
    {
        max-width: 78px;
        margin: 0;
    }

}
.Text-executor
{
color:#000000;
font-family: Arial, sans-serif;
font-weight: 2px;

}
.Text-FAQ
{
color:#000000;
font-family: Arial, sans-serif;
font-weight: 2px;
}
.Text-Blog
{
color:#000000;
font-family: Arial, sans-serif;
font-weight: 2px;
}
.ask-question-text
{
color:#000000;
font-family: Arial, sans-serif;
font-weight: 2px;
}
.ask-order-text
{
color:#ffffff;
font-family: Arial, sans-serif;
font-weight: 2px;
}
.ask-entrance-text
{
color:#ffffff;
font-family: Arial, sans-serif;
font-weight: 2px;
}
.logo-icon
{
margin-top: 13px;
margin-bottom: 8px;
margin-left: 5px;
}
</style>
<style scoped-screen>
/*.R
{
position: absolute;
}*/
.screen
{
    width: 100vw;    
    background-color: rgb(255, 255, 255); 
    padding-left: 16px;
    padding-right: 16px ;
    padding-top: 64px;
    display: flex;
    align-items: center;
    flex-direction: column;

    @media (min-width: 1440px) 
    {
      padding-left: 218px;
      padding-right: 218px;
      max-height: 900PX;
      padding-top: 80PX;
    }
}
.R
{
position: absolute;
z-index: -1;
}
.text
{
    width: 100%;
    max-width: 268px;
    height: 100%;   
    display: flex;
    justify-content: center; 
    align-items: center;    
    flex-direction: column;  
    text-align: center;      

    @media (min-width: 768px) 
    {
    max-width: 640px;
    margin-bottom: 40px;
    margin-left: 71,5px;
    margin-right: 71,5px;
    }
    
    @media (min-width: 1440px) 
    {
     max-width: 1003px; 
     max-height: 408px;
     margin-bottom: 80px;
    }


}
.specialists
{
    width: 100%;
    max-width: 268px; 
    height: 24px;
    margin-left: 10px ;
    margin-right: 10px;
    background: #FFFFFF;
    border: 1px solid #EDF2F8;
    border-radius: 999px;
    margin-bottom: 24px;
    @media (min-width: 1440px) 
    {
    margin-bottom: 40px;
    }

}
.Text-specialists
{
    font-family: Font Family/Name;
    font-weight: 600;
    font-style: SemiBold;
    font-size: Font Size/small;
    line-height: 18px;
    letter-spacing: 0%;
    vertical-align: bottom;
    color: #909399;
    font-size: 12px; 
    

}
.Autfasting
{
    width: 100%; 
    max-width: 288px;  
    height: 100%; 
    max-height: 120px;
    margin-top: 24px;
    margin-bottom: 24px;

    @media (min-width: 768px)
    {
    max-width: 640px;
    max-height: 216px; 
    margin-top: 0%;
    margin-bottom: 0%;
    }
}
.first-blok
{
    display: flex;
    justify-content: space-between; 
    width: 100%;
    max-width: 288px;   
    height: 100%;
    max-height: 40px;
    padding-left: 87.5px;
    padding-right: 87.5px;
    @media (min-width: 768px) 
    {
    max-width: 640px; 
    max-height: 72px;
    display: flex;
    justify-content: center;
    }
    @media (min-width: 1440px) 
    {
    padding: 0;
    max-width: 314px;
    max-height: 120px;
    display: flex;
    justify-content: flex-start;
    }
}
.second-blok
{
    width: 100%;
    max-width: 288px;   
    height: 100%;
    max-height: 40px;
    padding-left: 8px;
    padding-right: 8px;
    display: flex;
    justify-content: space-between; 
    @media (min-width: 768px) 
    {
    max-width: 640px; 
    max-height: 72px;
    display: flex;
    justify-content: center;
    }
    @media (min-width: 1440px) 
    {
    padding: 0;
    max-width: 689px;
    max-height: 120px;
    }
}
.third-blok
{
    width: 100%;
    max-width: 288px;   
    height: 100%;
    max-height: 40px;
    display: flex;
    justify-content: space-between; 
    @media (min-width: 768px) 
    {
    max-width: 640px; 
    max-height: 72px;
    display: flex;
    justify-content: center;
    }
   @media (min-width: 1440px)  
    {
    max-width: 943px; 
    max-height: 120px;  
    }
    @media (min-width: 1440px) 
    {
     margin-bottom: 40px;
    }
}
.Text-how
{
    display: flex;
    justify-content: center; 
    align-items: center;     
    width: 100%;  
    max-width: 57px; 
    height: 100%;
    max-height: 40px;
    @media (min-width: 768px) 
    {
    max-width: 113px; 
    max-height: 72px;
    }
   @media (min-width: 1440px)  
    {
    max-width: 300px; 
    max-height: 120px;
    }

}
.Text-outstaffing
{
    display: flex;
    justify-content: center; 
    align-items: center;     
    width: 100%; 
    max-width: 216px;
    max-height: 40px;  
    height: 100%;
    @media (min-width: 768px) 
    {
    max-width: 431px; 
    max-height: 72px;
    }
    @media (min-width: 1440px)  
    {
max-width: 689px;
max-height: 120px;
    }

}
.Text-only-better
{
    display: flex;
    justify-content: center; 
    align-items: center;     
    width: 100%; 
    max-width: 218px;  
    max-height: 40px;  
    height: 100%;
    @media (min-width: 768px) 
    {
    max-width: 435px; 
    max-height: 72px;
    }
    @media (min-width: 1440px)  
    {
max-width: 689px;
max-height: 120px;
    }

}
.style-text
{
    color: #1D3461; 
    font-family: Font Family/Name;
    font-weight: 700;
    font-style: Bold;
    font-size: Font Size/large;
    line-height: Line Height/large;
    letter-spacing: 0%;
    font-size: 30px;  
    @media (min-width: 768px) {
    font-size: 50px;
    line-height: 1.3;
    }
    @media (min-width: 1440px) {
    font-size: 80px;
    line-height: 1;

    }
}
.icon
{
    width: 100%;
    height: 100%;
    max-width: 46px;
    max-height: 40px;
    @media (min-width: 768px) 
    {
    max-width: 72px;
    max-height: 72px;
    }   
    @media (min-width: 1440px)  
    {
    max-width: 100px;
    max-height: 100px;
    }
}
.style-how-svg
{
    width: 30.87718391418457;
    height: 35.701744079589844;
    top: -0.26px;
    left: 4.63px;
    opacity: 1;
}
.dop-icon
{
    width: 15.438591957092285px;
    height: 15.438591957092285px;
    border-radius: 999px;
    background: rgba(29, 52, 97, 1);
    display: flex;
    justify-content: center; 
    align-items: center;
    position: absolute;
    margin-top: 24.6px;
}
.It
{
    width: 100%; 
    max-width: 288px;  
    height: 100%;
    max-height: 96px;
    font-family: Font Family/Name;
    font-weight: 500;
    font-style: Medium;
    font-size: Font Size/base 2;
    line-height: Line Height/base 2;
    letter-spacing: 0%;
    text-align: center;
    margin-top: 24px;
    color: #606266;

    @media (min-width: 768px) 
    {
    max-width: 640px;
    max-height: 48px;
    }
    @media (min-width: 1440px) 
    {
     margin-top: 40px;
    }

}
.style-figma
{
    width: 100%;
    max-width: 40px;
    max-height: 40px;
    height: 100%;
    opacity: 1;
    @media (min-width: 768px) 
    {
    max-width: 72px;
    max-height: 72px;
    }
    @media (min-width: 1440px)  
    {
    max-width: 100px;
    max-height: 100px;
    }

}
.style-man
{
    width: 100%;
    height: 100%;
    max-width: 46px;
    max-height: 40px;
    margin-right: 7.5px;
    @media (min-width: 768px) 
    {
    max-width: 83.5px;
    max-height: 72px;
    }
    @media (min-width: 1440px)  
    {
    max-width: 100px;
    max-height: 100px;
    }

}
.choose-specialist
{
    width: 267px;
    height: 40px;  
    background: #FDC500;
    border-radius: 999px;
    margin-left: 10.5px;
    margin-right: 10.5px;
    display: flex;
    justify-content: flex-start;
    margin-bottom: 40px;
    @media (min-width: 1440px) 
    {
     margin-bottom: 80px;
    }

}
.icon-specialist
{
    width: 229px;
    height: 40px; 
    border-radius: 999px;
    background: var(--Primary-color-dark-2, #204389);
    padding: 8px 20px;
}
.Text-specialist
{
    color:#ffffff;
    font-family: Arial, sans-serif;
    font-weight: 2px;
}
.Product
{
    width: 100%;
    max-width: 252px;
    height: 100%;
    max-height: 152px; 
    margin-left: 18px;
    margin-right: 18px;
    margin-bottom: 40px;
    @media (min-width: 768px) 
    {
     max-width: 520px;
     max-height: 68px;
     display: flex;
     justify-content: space-between;
    }
    @media (min-width: 1440px) 
    {
     margin-bottom: 80px;
    }

}
.Product-week
{
 margin-top: 16px;
 @media (min-width: 768px)
 {
  margin-top: 0%;
 }
}
.Collaboration
{
    width: 100%;
    max-width: 288px;
    height: 100%;
    max-height: 127.72px;
    @media (min-width: 768px) 
    {
     max-width: 640px;
     max-height: 80px;
    }
}
.Text-Collaboration
{
    color: #C0C4CC;
    font-family: Font Family/Name;
    font-weight: 500;
    font-style: Medium;
    font-size: Font Size/base 2;
    line-height: Line Height/base 2;
    letter-spacing: 0%;
    text-align: center;
}
.first-blok-second-blok
{
  width: 1003px;
  height: 120px;
  display: flex;
  justify-content: center; 
  align-items: center;     
  gap: 20px;              
}
</style>


/* <!-- </style>

  </div>

  <header>
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />

    <div class="wrapper">
      <HelloWorld msg="You did it!" />
    </div>
  </header>

  <main>
    <TheWelcome />
  </main>
</template> --> */

<style scoped>
/* header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
} */
</style>
